# Kibana Setup — ดู Log ของ tasktoday

คู่มือตั้งค่า Kibana ให้ดู log ของ tasktoday ได้ (ทำครั้งเดียว) สำหรับคนที่เข้า Kibana ได้แล้วแต่ยังไม่เห็นข้อมูล

---

## ข้อมูลพื้นฐานของ tasktoday

tasktoday เขียน log เข้า Elasticsearch **โดยตรงจากแอป** (ไม่ผ่าน filebeat) แยกเป็น audit + access

### ⚠️ สำคัญ: บน cluster จริงมี index อยู่ 2 ชุด — เลือกให้ถูก

จากการเช็ค `_cat/indices` จริง พบว่ามี 4 index:

| Index | docs.count (ตอนเช็ค) | ขนาด | คืออะไร | ใช้ตัวนี้ไหม |
|---|---|---|---|---|
| `tasktoday-access-logs-prod` | 610,691 | 187 MB | **access ของ production จริง** | ✅ ใช่ |
| `tasktoday-audit-logs-prod` | 13,981 | 8.3 MB | **audit ของ production จริง** | ✅ ใช่ |
| `tasktoday-access-logs` | 49,152 | 22 MB | access เก่า/dev/uat (ชื่อ default) | ไม่ (เว้นแต่จะดู dev) |
| `tasktoday-audit-logs` | 164 | 575 KB | audit เก่า/dev/uat (ชื่อ default) | ไม่ (เว้นแต่จะดู dev) |

**ข้อมูล production จริงอยู่ที่ index ที่มี `-prod` ต่อท้าย** (docs เยอะกว่ามาก) ส่วนตัวที่ไม่มี suffix เป็นชื่อ default จาก `.env.example` มีข้อมูลน้อย น่าจะเป็น dev/uat หรือ config เก่าก่อนจะเปลี่ยนมาเป็น `-prod`

### 2 ประเภท log

| ประเภท | เก็บอะไร | retention | time field |
|---|---|---|---|
| audit (`...-audit-logs-prod`) | compliance trail — ใครทำอะไร, login, เปลี่ยนสิทธิ์, แก้ข้อมูล | 365 วัน | `timestamp` |
| access (`...-access-logs-prod`) | traffic — page views, api calls, heartbeat ("ใครออนไลน์") | 90 วัน | `timestamp` |

- ES host / Kibana: อยู่ cluster เดียวกับ MCP/haop ที่ `192.168.10.23` (ES = `:9200`, Kibana = `:5601`)
- time field ของทุก index คือ **`timestamp`** (ไม่ใช่ `@timestamp`)

---

## STEP 0 — เช็คก่อนว่ามี log เข้า ES จริงไหม (ก่อนตั้ง data view)

ถ้า index ยังว่าง การตั้ง data view ก็จะเห็นว่างเปล่า เลยต้องเช็คตรงนี้ก่อน

### วิธี A — ผ่าน Kibana Dev Tools (แนะนำ)
1. เข้า Kibana → เมนูซ้าย (☰) → **Management** → **Dev Tools**
2. รันคำสั่งนี้ทีละอัน:

```
GET _cat/indices/tasktoday-*?v
```
- ดูคอลัมน์ `docs.count` — ถ้า > 0 แปลว่ามี log เข้าแล้ว
- ถ้า **ไม่เห็น index เลย** → ข้ามไปหัวข้อ "Troubleshooting" ด้านล่าง

```
GET tasktoday-audit-logs/_search
{ "size": 5, "sort": [{ "timestamp": "desc" }] }
```
```
GET tasktoday-access-logs/_search
{ "size": 5, "sort": [{ "timestamp": "desc" }] }
```
- เห็น document เด้งมา = พร้อมตั้ง data view

### วิธี B — ผ่าน browser ตรงๆ
เปิด URL เหล่านี้ (ปรับ host ตามจริง):
```
http://192.168.10.23:9200/_cat/indices/tasktoday-*?v
http://192.168.10.23:9200/tasktoday-audit-logs/_search?pretty&sort=timestamp:desc&size=5
```

---

## STEP 1 — สร้าง Data View ใน Kibana

Data View คือสิ่งที่บอก Kibana ว่า "ให้ดู index ไหน" — ต้องสร้างก่อนถึงจะใช้ Discover ได้

1. เข้า Kibana → เมนูซ้าย (☰) → **Management** → **Stack Management**
2. ใต้หัวข้อ **Kibana** → เลือก **Data Views**
3. กด **Create data view**
4. กรอก (ใช้ชื่อ index ที่มี `-prod` เพราะคือ production จริง):
   - **Name**: `tasktoday-audit (prod)` (ตั้งชื่ออะไรก็ได้ ไว้จำ)
   - **Index pattern**: `tasktoday-audit-logs-prod`
     - ถ้าอยากเห็น prod + dev/uat รวมกัน ใช้ `tasktoday-audit-logs*` (มี `*` ท้าย)
     - ถ้าอยากเห็นทั้ง audit + access ในอันเดียว ใช้ `tasktoday-*`
   - ขวามือจะขึ้นว่า "Your index pattern matches X sources" = match ถูกแล้ว
   - **Timestamp field**: เลือก **`timestamp`** ⚠️ (อย่าเลือก "I don't want to use a time filter")
5. กด **Save data view to Kibana**
6. ทำซ้ำอีกรอบสำหรับ access log:
   - **Name**: `tasktoday-access (prod)`
   - **Index pattern**: `tasktoday-access-logs-prod`
   - **Timestamp field**: `timestamp`

---

## STEP 2 — ดู Log ใน Discover

1. เมนูซ้าย (☰) → **Analytics** → **Discover**
2. มุมซ้ายบน เลือก **Data View** → `tasktoday-audit (prod)` (หรือ `tasktoday-access (prod)`)
3. มุมขวาบน ตั้ง **time range** ให้ครอบช่วงที่อยากดู
   - ⚠️ จุดนี้พลาดกันบ่อย — ถ้า range แคบไป (เช่น Last 15 minutes) จะเห็นว่าง ลองตั้งเป็น **Last 7 days** ก่อน
4. ควรเห็น log เด้งขึ้นมาเป็นแถวๆ

---

## STEP 3 — Filter / ค้นหาที่ใช้บ่อย

พิมพ์ใน search bar ของ Discover (ภาษา KQL):

**Audit log (`tasktoday-audit-logs`)**
- ดู login ทั้งหมด: `action: "login"`
- ดูการกระทำของคนคนเดียว: `user.email: "someone@betimes.biz"`
- ดูเฉพาะ error: `level: "error"`
- ดูการแก้ข้อมูลใน module หนึ่ง: `module: "employee"`
- ดูว่าใครแตะ record ไหน: `target.type: "task" and target.id: "xxxx"`
- รวมเงื่อนไข: `user.email: "a@betimes.biz" and action: "login"`

field ที่ filter ได้: `action`, `module`, `level`, `user.email`, `user.role`, `user.ip`, `target.type`, `environment`, `auth_info.method`

**Access log (`tasktoday-access-logs`)**
- ดูการเรียก API: `method: "POST"`
- ดู path หนึ่งๆ: `path: "/api/tasks"`
- ดูเฉพาะคนที่ login แล้ว: `authenticated: true`
- ดูว่าใครออนไลน์: `kind: "heartbeat"`

field ที่ filter ได้: `method`, `path`, `authenticated`, `kind`, `user.email`, `user.role`

---

## STEP 4 — สร้าง Dashboard

Dashboard = หน้ารวมกราฟหลายอัน (panel) ไว้ดูภาพรวมแทนการไล่อ่าน log ทีละแถว

### 4.1 เปิด Dashboard ใหม่
1. เมนูซ้าย (☰) → **Analytics** → **Dashboard**
2. กด **Create dashboard**
3. ตั้ง time range มุมขวาบนให้ครอบช่วงที่มีข้อมูล (เช่น Last 90 days) — dashboard ทั้งหน้าใช้ range นี้ร่วมกัน

### 4.2 เพิ่ม panel แรก
1. กด **Create visualization** → เปิด **Lens** (เครื่องมือลาก-วางสร้างกราฟ)
2. มุมซ้ายบนของ Lens เลือก **data view** ให้ถูก (`tasktoday-audit (prod)` หรือ `tasktoday-access (prod)`)
3. เลือกชนิดกราฟจาก dropdown มุมขวาบน (Bar, Line, Metric, Table, Pie ฯลฯ)
4. **ลาก field จากแถบซ้ายเข้าไปวางในแกน** (Horizontal axis / Vertical axis / Breakdown) — ดูตัวอย่างข้างล่าง
5. กด **Save and return** → กลับมาที่ dashboard
6. ลากขอบ panel เพื่อปรับขนาด/ตำแหน่ง

### 4.3 ทำซ้ำให้ครบทุก panel แล้วกด **Save** (มุมขวาบน) ตั้งชื่อ dashboard เช่น `tasktoday – Overview`

---

### ตัวอย่าง panel ที่มีประโยชน์ (ทำตามได้ทันที)

> วิธีอ่าน: "data view" = เลือกตัวไหน, "ชนิด" = เลือกกราฟแบบไหน, ที่เหลือคือ field ที่ลากเข้าแต่ละแกน

**A. จำนวน activity ต่อวัน (timeline ภาพรวม)**
- data view: `tasktoday-audit (prod)`
- ชนิด: **Bar vertical** (หรือ Line)
- Horizontal axis: `timestamp`  → เลือก interval = Daily
- Vertical axis: **Count of records**

**B. Top 10 ผู้ใช้ที่ active ที่สุด**
- data view: `tasktoday-audit (prod)`
- ชนิด: **Bar horizontal** (หรือ Table)
- Vertical axis (rows): `user.email` → Top values, size = 10
- Horizontal axis (metric): **Count**

**C. สัดส่วน action แต่ละประเภท**
- data view: `tasktoday-audit (prod)`
- ชนิด: **Pie** (หรือ Donut)
- Slice by: `action` → Top values, size = 10
- Size: **Count**

**D. Error ต่อ module**
- data view: `tasktoday-audit (prod)`
- ชนิด: **Bar horizontal**
- ใส่ filter ที่ panel: `level: "error"` (ช่อง search ใน Lens)
- Vertical axis: `module` → Top values
- Horizontal axis: **Count**

**E. Login ต่อวัน**
- data view: `tasktoday-audit (prod)`
- ชนิด: **Bar vertical**
- filter: `action: "login"`
- Horizontal axis: `timestamp` (Daily)
- Vertical axis: **Count**

**F. ตัวเลขสรุปใบเดียว (จำนวน request วันนี้)** — access log
- data view: `tasktoday-access (prod)`
- ชนิด: **Metric**
- Metric: **Count**
- (ตั้ง time range dashboard เป็น Today)

**G. Top API paths ที่ถูกเรียกบ่อย** — access log
- data view: `tasktoday-access (prod)`
- ชนิด: **Table**
- Rows: `path` → Top values, size = 20
- Metric: **Count**

**H. ใครออนไลน์ (heartbeat ล่าสุดต่อคน)** — access log
- data view: `tasktoday-access (prod)`
- ชนิด: **Table**
- filter: `kind: "heartbeat"`
- Rows: `user.email` → Top values
- Metric: **Last value** ของ `timestamp` (หรือ Count)

---

### เกร็ด Dashboard
- **filter ทั้งหน้า**: พิมพ์ KQL ในช่อง search บนสุดของ dashboard → มีผลกับทุก panel พร้อมกัน (เช่น `environment: "production"`)
- **เจาะเวลา**: ลากคลุมช่วงบนกราฟ timeline → ทุก panel จะ zoom ตาม
- **แชร์/บันทึกถาวร**: ปุ่ม **Save** เก็บ dashboard ไว้ใช้ครั้งหน้า, ปุ่ม **Share** สร้างลิงก์ส่งให้คนอื่น
- **auto refresh**: ที่ time picker กดลูกศร → ตั้ง refresh ทุก X วินาที ถ้าอยากดูแบบ near real-time
- อยากได้กราฟเร็วๆ ไม่ต้องตั้งเอง: จาก **Discover** คลิก field ฝั่งซ้าย → **Visualize** → ปรับแล้ว Save เข้า dashboard ได้เลย

---

## Troubleshooting — ถ้าไม่เห็น index หรือไม่มีข้อมูล

ไล่เช็คตามลำดับ:

1. **สร้าง index ก่อนหรือยัง** — index ถูกสร้างโดยสคริปต์ ต้องรันครั้งเดียวต่อ environment:
   ```
   node --env-file=.env scripts/es-bootstrap.mjs
   ```
   (รันบน VM ที่ deploy tasktoday — สคริปต์จะสร้าง index ที่ยังไม่มีให้)

2. **แอปชี้ไป ES ถูก host ไหม** — เช็คใน `.env` ของ tasktoday บน VM:
   - `ELASTICSEARCH_NODE` ต้องชี้ไป ES จริง (เช่น `http://192.168.10.23:9200`) ไม่ใช่ `localhost`
   - `ELASTICSEARCH_AUDIT_INDEX` / `ELASTICSEARCH_ACCESS_INDEX` ตรงกับ index pattern ที่ตั้งใน data view

3. **ES มี security เปิดไหม** — ถ้า cluster ต้อง auth ต้องกรอก `ELASTICSEARCH_USERNAME`/`PASSWORD` หรือ `ELASTICSEARCH_API_KEY` ใน `.env` ไม่งั้นแอปเขียน log ไม่เข้า (แต่ internal network ส่วนใหญ่ปิด security = เว้นว่างได้)

4. **แอปมี activity ให้ log ไหม** — ลอง login / ใช้งาน tasktoday สัก 2-3 action แล้วรอ ~10 วินาที ค่อยเช็ค `docs.count` ใหม่

5. **time range ใน Discover** — ถ้า index มี doc แต่ Discover ว่าง = range แคบไป ขยายเป็น Last 30 days

6. **network ถึง ES ไหม** — จาก VM ของแอป: `curl http://192.168.10.23:9200/_cluster/health?pretty`
   - `status: green`/`yellow` = ok (single-node เป็น yellow ปกติ)
   - ต่อไม่ได้ = firewall / network ระหว่าง VM แอป กับ ES

---

## สรุป checklist สั้นๆ

- [x] STEP 0: Dev Tools → `GET _cat/indices/tasktoday-*?v` → เจอ 4 index, prod อยู่ที่ `...-prod` (docs เยอะ)
- [ ] STEP 1: Stack Management → Data Views → สร้าง `tasktoday-audit-logs-prod` (time field = `timestamp`)
- [ ] STEP 1: สร้าง `tasktoday-access-logs-prod` ด้วย
- [ ] STEP 2: Discover → เลือก data view → ตั้ง time range (Last 7 days) → เห็น log
- [ ] STEP 3: ลอง filter เช่น `action: "login"`
- [ ] (ถ้าไม่เห็นข้อมูล) ไล่ Troubleshooting ข้อ 1-6
