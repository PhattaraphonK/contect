# sao-gis — งานแก้ SonarQube

- **Sonar project:** `sao:gis` — https://codescan-sonarqube.audit.go.th/dashboard?id=sao%3Agis&codeScope=overall
- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-gis` (branch `main` @ `81eb1e3`)
- **ที่มา:** รายการ 5 issue ที่ copy จากหน้า Sonar (2026-11-25)
- **ยังไม่ยืนยัน:** Sonar scan จาก branch/commit ไหน (ยังไม่ได้ดึง `project_analyses`) → ก่อนแก้ ดู "Last analysis" ในหน้า Sonar ว่าตรงกับ `main` ไหม
- **เลขบรรทัดในไฟล์นี้** อ้างจาก `main` บนเครื่อง ณ วันที่เขียน

## สถานะ (2026-11-25)

- ✅ **แก้ครบ 5 ข้อแล้ว** บน branch `fix/sonar-interrupted-exception` · **ยังไม่ commit**
- ✅ **build + เทสต์ทั้งชุด (JDK 8):** 85/85 ผ่าน · BUILD SUCCESS
- ✅ **เพิ่มเทสต์ใหม่** `src/test/java/sao/gis/InterruptedSleepTests.java` (6 เคส) ใช้ HTTP server จำลองบน localhost แทน ES
  - ตรวจว่าถ้า interrupt ระหว่าง sleep → method ไม่พังและ thread ยังรู้ว่าถูก interrupt
  - ตรวจว่าถ้าไม่ interrupt → ยังรอ ≥1 วินาที และยิง request ไป ES path เดิม
- ✅ **พิสูจน์ว่าเทสต์จับปัญหาได้จริง:** รันเทสต์ใหม่กับโค้ดเดิมจาก `main` → เคส interrupt fail 4/4 ตามคาด
- ⏳ **ยังไม่ได้ทดสอบ:** รันแอปจริง (login → นำเข้า shp → แก้ icon → ลบ layer → logout) เพราะยังไม่มีระบบรันบนเครื่องที่ไม่แตะ UAT
- ⏳ **รอ Sonar scan รอบใหม่** เพื่อยืนยันว่า issue ทั้ง 5 หายไป
- **ทริคการ build:** อย่า bind mount repo ตรง ๆ เพราะ resource 5,207 ไฟล์ก๊อปผ่าน mount ช้ามาก ให้ใช้ `tar … | docker cp -` ส่งเข้า container แล้ว build ข้างใน (~1–2 นาที)

## สรุป

| ลำดับ | เรื่อง | ไฟล์ : บรรทัด | Rule | ความเสี่ยงตอนแก้ |
|---|---|---|---|---|
| 1 | `Thread.sleep` หลังเขียน ES แล้วกลืน InterruptedException | `SaveFileShpService.java:204` (นำเข้า shp) | java:S2142 | ต่ำ |
| 2 | เหมือนข้อ 1 | `ApiController.java:324` (`/deletedata`) | java:S2142 | ต่ำ |
| 3 | เหมือนข้อ 1 | `ApiController.java:396` (`/editicon/shp`) | java:S2142 | ต่ำ |
| 4 | `Thread.sleep` ตอน logout กลืน exception ทิ้งเงียบ | `security/HttpCookie.java:37` | java:S2142 | ต่ำมาก |
| 5 | เทสต์เทียบค่ากับตัวเอง | `src/test/.../option/UnirestServiceTest.java:99` | java:S5863 | ไม่มี (แก้แค่เทสต์) |

**ลำดับที่แนะนำ:** ข้อ 1–4 เป็น rule เดียวกันและแก้แบบเดียวกัน → รวมเป็น **1 commit** · ข้อ 5 แยกอีก **1 commit** (แตะแค่เทสต์)
ทั้ง 5 ข้อไม่เปลี่ยนพฤติกรรมของแอปในการใช้งานปกติ และไม่กระทบแอปอื่น

---

## Task 1–3: InterruptedException หลังเขียน ES (S2142)

### ทำไมโค้ดเดิมมี `Thread.sleep(1000)`
ES จะ refresh index ทุก ~1 วินาที หลังเพิ่ม/ลบ/แก้ layer ใน `gis_layers_v4` หน้าเว็บจะโหลดรายการ layer ใหม่ทันที โค้ดจึงรอ 1 วิให้ข้อมูลใหม่ค้นเจอก่อน
→ **ต้องคง sleep ไว้** ถ้าเอาออก ผู้ใช้อาจไม่เห็น layer ที่เพิ่งนำเข้าจนกว่าจะรีเฟรช

### ปัญหาที่ Sonar ชี้
`Thread.sleep` อยู่ใน `try { … } catch (Exception e)` ถ้า thread ถูก interrupt (เช่น ตอน shutdown แอป) สถานะ interrupt จะหายไป

### วิธีแก้ (เหมือนกันทั้ง 3 จุด)
เพิ่ม `catch (InterruptedException e)` **ก่อน** `catch (Exception e)` แล้ว interrupt คืน:

```java
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    logger.error("<ชื่อ method> interrupted", e);
} catch (Exception e) {
    logger.error("<ชื่อ method> failed", e);   // ของเดิม
}
```

| จุด | method | ข้อความ log ที่ใช้ |
|---|---|---|
| `SaveFileShpService.java:204` | `step2SaveES` | `step2SaveES interrupted` |
| `ApiController.java:324` | `deletedata` | `deletedata interrupted` |
| `ApiController.java:396` | `EditIconFile` | `EditIconFile interrupted` |

### ผลกระทบ
- **ใช้งานปกติ:** ไม่เปลี่ยน การ interrupt แทบไม่เกิดระหว่างที่มี request
- **ตอนถูก interrupt (เช่น shutdown):** เดิม sleep สั้นลงแล้วทำงานต่อเงียบ ๆ ตอนนี้จะเขียน log error ด้วย และ thread รู้ว่าถูก interrupt
- **response / redirect:** ยังเหมือนเดิม (นำเข้า shp ยัง redirect, `deletedata` ยังคืน `{}`)
- **กระทบแอปอื่น / ข้อมูลเดิม:** ไม่มี

### ทดสอบ
- [ ] build + test ผ่าน (ดู "วิธีตรวจ" ด้านล่าง)
- [ ] (ถ้ารันบนเครื่องได้) นำเข้า shp → layer ใหม่ขึ้นในรายการ · แก้ icon/กลุ่ม → เปลี่ยนตาม · ลบ layer → หายจากรายการ

---

## Task 4: `HttpCookie.clear_cookie` (S2142)

### โค้ดเดิม
```java
try{
Thread.sleep(1000);
}catch(Exception e){}
```
ใช้ตอน logout (`/gis/logout`, `/gis/authtest`) หลังเคลียร์ cookie `x-ds` จะรอ 1 วิ แล้ว redirect ไป Keycloak logout · catch ว่าง ไม่มี log

### วิธีแก้
```java
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}
```

### ผลกระทบ
- ไม่เปลี่ยนพฤติกรรม logout
- `Thread.sleep` throw ได้แค่ InterruptedException (ที่ catch แล้ว) กับ IllegalArgumentException (เกิดไม่ได้กับค่า 1000) จึงไม่มี exception ใดหลุดออกมา

### ทดสอบ
- [ ] build + test ผ่าน
- [ ] (ถ้ารันบนเครื่องได้) login → logout → กลับหน้า Keycloak และ cookie `x-ds` ถูกลบ

---

## Task 5: `UnirestServiceTest.getTest` (S5863)

### โค้ดเดิม (บรรทัด 98–99)
```java
assertNotNull(data, "Result should not be null");
assertEquals(data, data);   // ← เทียบกับตัวเอง ผ่านเสมอ ไม่ได้ทดสอบอะไร
```

### วิธีแก้
**ลบบรรทัด 99** เพราะ `assertNotNull` บรรทัด 98 ตรวจสิ่งเดียวกันอยู่แล้ว · ถ้าไม่มีใครใช้ `assertEquals` ในไฟล์ต่อ ให้ลบ import บรรทัด 3 ด้วย

ไม่แนะนำแก้เป็น `assertEquals("", data)` เพราะผลจะขึ้นกับ network ของเครื่องที่รันเทสต์ (host `fake-url` ต้อง resolve ไม่ได้) ทำให้เทสต์ไม่เสถียร

### ผลกระทบ
- แก้แค่เทสต์ ไม่กระทบแอป

---

## วิธีตรวจหลังแก้

- [ ] **branch:** แตกใหม่จาก `main` เช่น `fix/sonar-interrupted-exception`
- [ ] **build + test ด้วย JDK 8 ใน Docker:** เครื่องมีแค่ JRE 8 ส่วน JDK 17/19 ใช้กับ Lombok รุ่นที่โปรเจกต์ใช้ไม่ได้
  ```bash
  MSYS_NO_PATHCONV=1 docker run --rm -v "C:/Users/DaySz/Desktop/SAO/sao-gis:/app" -v sao-gis-m2:/root/.m2 -w /app maven:3.8.8-eclipse-temurin-8 mvn -B clean package
  ```
  (volume `sao-gis-m2` เก็บ library ไว้แล้วจากการ build ครั้งแรก)
- [ ] **commit:** ข้อ 1–4 = 1 commit, ข้อ 5 = 1 commit (commit เมื่อเจ้าของสั่งเท่านั้น)
- [ ] **ยืนยันผล:** หลัง Sonar scan รอบใหม่ issue ทั้ง 5 ต้องหายและไม่มี issue ใหม่โผล่

---

## คำถามที่ต้องตัดสิน

1. Sonar scan จาก branch ไหน (`main` หรือ `master`) และ prod deploy จาก branch ไหน?
