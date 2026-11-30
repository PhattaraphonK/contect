# sao-gis — งานแก้ SonarQube รอบ 2: Cognitive Complexity

- **Sonar project:** `sao:gis` — https://codescan-sonarqube.audit.go.th/dashboard?id=sao%3Agis&codeScope=overall
- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-gis` · อ้างอิง `main` @ `915c70c` (รวมงานรอบ 1 แล้ว)
- **ที่มา:** issue 2 รายการที่ copy จากหน้า Sonar (2026-11-25)
- **Rule:** java:S3776 — Cognitive Complexity ของ method ต้องไม่เกิน 15
- **รอบก่อนหน้า:** [sao-gis-sonar-task.md](sao-gis-sonar-task.md) (InterruptedException) · commit แล้ว `915c70c`

## สถานะ (2026-11-25)

- ✅ **แก้ครบ 2 ข้อ** · commit `abbdf4a` อยู่บน `main` ในเครื่องแล้ว · **ยังไม่ push** (ทำงานบน `main` ตรง ๆ ไม่แตก branch)
- ✅ **เขียนเทสต์ล็อกพฤติกรรมเดิมก่อน refactor** แล้วรันกับโค้ดเดิม: 39/39 ผ่าน
  - `FilterCheckAuthenticationTests` (10 เคส)
  - `DataInHomeServiceGoldenTests` (5 เคส: ครบ 13 กลุ่ม + กลุ่มอื่น + ไม่มีกลุ่ม + field ว่าง เช็กทุก field และลำดับกลุ่ม)
- ✅ **หลัง refactor build + เทสต์ทั้งชุด (JDK 8):** 100/100 ผ่าน · BUILD SUCCESS
- ✅ **Complexity หลังแก้ (นับด้วยมือตามกติกา S3776):**
  - `getAuthentication` = 7 · `isSessionCookie` = 1 · `toAuthentication` = 1
  - `getLayer` ≈ 3 · `toLayerModel` = 2 · `append` = 1 · `addToLayer13` = 1 · `mergeGroups` = 4
- ⏳ **ยังไม่ได้ทดสอบ:** เปิดหน้าแรกและ login ในแอปจริง
- ⏳ **รอ Sonar scan รอบใหม่** เพื่อยืนยันผล

## สรุป

| ลำดับ | เรื่อง | ไฟล์ : method | Complexity | ขนาดงาน | ความเสี่ยงตอนแก้ |
|---|---|---|---|---|---|
| 1 | method ตรวจ cookie login ซ้อนลึกเกิน | `security/FilterCheck.java:65` `getAuthentication` | 16 → ≤15 | เล็ก | ⚠ กลาง (เป็นด่านยืนยันตัวตนของทุก request) |
| 2 | method สร้างรายการ layer หน้าแรกยาวและซ้ำ | `service/DataInHomeService.java:62` `getLayer` | 71 → ≤15 | กลาง | กลาง (หน้าแรกของทุกคน แต่มีเทสต์ 14 ตัวคุมอยู่) |

**ลำดับที่แนะนำ:** ทำข้อ 1 ก่อน เพราะแก้น้อยและเสร็จเร็ว แต่ต้องเทสต์ให้ละเอียดเพราะเป็นเรื่อง login · ข้อ 2 ตามมา · แยก **1 commit ต่อ 1 ข้อ**

**หลักของรอบนี้:** เป็นการ refactor ล้วน ๆ **พฤติกรรมต้องเหมือนเดิมทุกอย่าง** รวมถึงจุดแปลก ๆ ของโค้ดเดิม (ระบุไว้ในแต่ละข้อ) ถ้าอยากแก้จุดแปลกนั้นให้เปิดเป็นงานแยก

---

## Task 1: `FilterCheck.getAuthentication` (16 → ≤15)

### โค้ดเดิมทำอะไร
ทุก request: วนดู cookie ทั้งหมด → ถ้าเจอชื่อ `x-ds` และค่าไม่ว่าง → อ่าน JWT ด้วย `tokenService.readtoken` → สร้าง authentication ที่มีสิทธิ์ `ROLE_<role_code>`

### ทำไม complexity เกิน
`if (cookies != null)` → `for` → `if (ชื่อ x-ds)` → `if (ค่าไม่ว่าง)` → `try/catch` ซ้อนกัน 5 ชั้น คะแนนจึงพอกขึ้นตามความลึก (1+2+3+4+1+5 = 16)

### วิธีแก้
แตก method ย่อย และใช้ early return ให้ไม่ซ้อนลึก:

```java
public Authentication getAuthentication(HttpServletRequest request, HttpServletResponse response) {
    Cookie[] cookies = request.getCookies();
    if (cookies == null) {
        return null;
    }
    Authentication auth = null;
    for (Cookie cookie : cookies) {
        if (isSessionCookie(cookie)) {
            Authentication fromCookie = toAuthentication(cookie.getValue());
            if (fromCookie != null) {
                auth = fromCookie;          // ตัวท้ายที่อ่านได้ชนะ เหมือนเดิม
            }
        }
    }
    return auth;
}

private static boolean isSessionCookie(Cookie cookie) {
    String value = cookie.getValue();
    return "x-ds".equals(cookie.getName()) && value != null && !value.isEmpty();
}

private Authentication toAuthentication(String jwt) {
    try {
        JSONObject obj = new JSONObject(tokenService.readtoken(jwt));
        List<GrantedAuthority> authorities = new ArrayList<>();
        authorities.add(new SimpleGrantedAuthority("ROLE_" + obj.getString("role_code")));
        return new UsernamePasswordAuthenticationToken("user", null, authorities);
    } catch (Exception e) {
        return null;
    }
}
```

### พฤติกรรมที่ต้องคงไว้ (ห้ามเปลี่ยนในรอบนี้)
- **มี cookie `x-ds` หลายตัว** (เช่น path `/` กับ `/gis/`): โค้ดเดิมวนครบทุกตัว และ**ตัวท้ายที่อ่านสำเร็จชนะ** → ห้ามเปลี่ยนเป็น `findFirst` หรือ `break`
- **ตัวที่อ่านไม่สำเร็จ** (ค่าว่าง หรือ JSON ไม่มี `role_code`) ต้องถูกข้าม และไม่ล้างค่าที่ได้จากตัวก่อนหน้า
- **ไม่มี cookie หรือไม่มี `x-ds`** → คืน `null`
- **principal = `"user"` และ credentials = `null`** เหมือนเดิม
- **JWT ปลอมหรือหมดอายุยังได้ `ROLE_user`** (`readtoken` คืน `{"role_code":"user"}` เมื่อตรวจไม่ผ่าน) เป็นพฤติกรรมเดิม → refactor ต้องคงไว้

### ผลกระทบ
- **ทุก request ที่ต้อง login** ผ่าน method นี้ ถ้าพลาด user จะเข้าไม่ได้หรือได้สิทธิ์ผิด → ต้องเทสต์ให้ครบทุกกรณีข้างบน
- **กระทบแอปอื่น / ข้อมูลเดิม:** ไม่มี

### ทดสอบ
- [ ] **เทสต์เดิมใน `SecurityTests` ต้องผ่าน:** `getAuthenticationNoCookieReturnsNull`, `getAuthenticationWithUserRoleCookie` และตัวอื่น
- [ ] **เพิ่มเทสต์ล็อกพฤติกรรมเดิม** เขียนและรันกับโค้ด `main` ก่อน refactor ให้ผ่านก่อน แล้วค่อย refactor:
  - [ ] JWT ถูกต้อง `role_code=ADMIN` → `ROLE_ADMIN`
  - [ ] มี cookie อื่นแต่ไม่มี `x-ds` → `null`
  - [ ] `x-ds` ค่าว่าง → `null`
  - [ ] `x-ds` 2 ตัว (USER แล้วตามด้วย ADMIN) → ได้ `ROLE_ADMIN` (ตัวท้ายชนะ)
  - [ ] `x-ds` 2 ตัว (ADMIN แล้วตามด้วยค่าว่าง) → ยังเป็น `ROLE_ADMIN`
  - [ ] JWT ปลอม → `ROLE_user` (ล็อกพฤติกรรมเดิม)
- [ ] build + เทสต์ทั้งชุด (JDK 8) ผ่าน

---

## Task 2: `DataInHomeService.getLayer` (71 → ≤15)

### โค้ดเดิมทำอะไร
ตอนเปิดหน้าแรก `/gis/`:
1. ค้น ES `es.index` (100 รายการ)
2. แต่ละ layer → สร้าง `LayerModel` + JSON ของ layer + `GroupLayer`
3. จัดเข้า 14 กลุ่มตามชื่อกลุ่มภาษาไทย (`LayerModel13Set.layers_type1..14`)
4. รวมกลุ่มที่ชื่อซ้ำ แล้วใส่ลง model ให้ Thymeleaf

### ทำไม complexity สูงมาก
- **ternary `x.isNull(f) ? "no" : x.getString(f)` ~16 จุด** อยู่ในลูป แต่ละจุดได้คะแนนบวกตามความลึก
- **`switch` 14 case** ทุก case มี ternary `getLayers_typeN()==null ? new ArrayList : …` ซ้อนอยู่ใน try → for → switch จึงได้ +4 ต่อ case
- **lambda รวมกลุ่ม** มี if/else ซ้อนอยู่ใน try

### วิธีแก้ (refactor ล้วน ไม่เปลี่ยนผลลัพธ์)
1. **helper `textOr(JSONObject src, String key, String fallback)`** แทน ternary `isNull ? "no" : getString`
2. **helper `append(List<LayerModel> list, LayerModel layer)`** คืน list (ถ้า `null` สร้างใหม่) → แต่ละ case เหลือบรรทัดเดียว เช่น `layer13.setLayers_type1(append(layer13.getLayers_type1(), layer));`
3. **แตก method ตามหน้าที่:**
   - `toLayerModel(JSONObject hit)` — สร้าง `LayerModel`
   - `toLayerJson(JSONObject hit, String groupName)` — สร้าง JSON ของ layer
   - `addToLayer13(LayerModel13Set set, String groupName, LayerModel layer)` — switch 14 กลุ่ม
   - `mergeGroups(List<GroupLayer>)` — รวมกลุ่มชื่อซ้ำ
   - `getLayer` เหลือแค่ ค้น ES → วนเรียก method ข้างบน → ใส่ model
4. **ไม่แตะ** `LayerModel13Set`, template และชื่อ key ใน model (`layers13`, `layers`, `layers_json`)

### พฤติกรรมที่ต้องคงไว้ (ห้ามเปลี่ยนในรอบนี้)
- **ค่า fallback ต่างกันแต่ละที่:**
  - `LayerModel.layers_group` ถ้าว่าง = `"no"` ถ้ามีค่า = ชื่อกลุ่ม **ต่อท้ายด้วย `"B"`** (ใช้เป็น id ฝั่งหน้าเว็บ)
  - ชื่อกลุ่มที่ใช้จัดกลุ่มและใส่ใน JSON ถ้าว่าง = `"กลุ่มอื่นๆ"` (ไม่ใช่ `"no"`)
  - `img` = `path_css + img` หรือ `"no"`
- **JSON ของ layer ใช้ `getString` ตรง ๆ** สำหรับ `layers_title_name` และ `layers_geo_name` (ไม่มี fallback) ถ้า field ว่าง จะ throw → method จับ exception แล้ว**ไม่ใส่อะไรลง model เลย** ต้องคงไว้แบบนี้
- **ลำดับกลุ่ม:** ใช้ `HashMap` เหมือนเดิม ลำดับใน `layers` / `layers_json` จึงขึ้นกับ HashMap ห้ามเปลี่ยนเป็น `LinkedHashMap` ในรอบนี้ เพราะลำดับเมนูบนหน้าเว็บจะเปลี่ยน
- **กลุ่มที่ไม่ตรง 13 ชื่อ** (รวมถึง `"กลุ่มอื่นๆ"`) → `layers_type14`
- **สี `rgb`** สุ่มทุกครั้งเหมือนเดิม
- **field ที่ไม่ได้ใช้** (`password`, import `Unirest`, `CollectionUtils`, `Collectors`) ไม่ต้องลบในรอบนี้ ถ้า Sonar แจ้งแยกค่อยทำ

### ผลกระทบ
- **หน้าแรก `/gis/`:** เมนูซ้าย 14 กลุ่ม (`left_menu.html` → `layers13.layers_typeN`) และ `layers_json` ที่ `index.html` ใช้วาด layer บนแผนที่ ถ้าพลาด เมนูหรือ layer จะหายหรืออยู่ผิดกลุ่ม
- **กระทบแอปอื่น / ข้อมูลเดิม:** ไม่มี (อ่าน ES อย่างเดียว)

### ทดสอบ
- [ ] **เทสต์เดิม `DataInHomeServiceTest` 14 ตัวต้องผ่าน** (ครอบคลุมทุกกลุ่ม, ค่า null, รูป, JSON, response ว่าง, exception, การรวมกลุ่ม)
- [ ] **เพิ่มเทสต์เทียบผลแบบ "golden":** ป้อน ES response ชุดเดียวกัน (ครบ 13 กลุ่ม + กลุ่มอื่น + ไม่มีกลุ่ม + field ว่าง) แล้วเทียบผลทุก field ของ `layers13` / `layers` / `layers_json` (ยกเว้น `rgb` ที่สุ่ม)
  - รันกับโค้ด `main` ก่อนเพื่อเก็บผลลัพธ์ แล้วรันกับโค้ดที่ refactor ต้องได้ผลเหมือนกันทุกตัว
- [ ] **เพิ่มเทสต์:** `layers_title_name` ว่าง → model ไม่มี key `layers13` (ล็อกพฤติกรรมเดิม)
- [ ] build + เทสต์ทั้งชุด (JDK 8) ผ่าน

---

## วิธีตรวจหลังแก้

- [ ] **branch:** แตกใหม่จาก `main` เช่น `fix/sonar-cognitive-complexity`
  - branch `fix/sonar-interrupted-exception` เดิมไม่มีงานค้างแล้ว (งานถูก commit ลง `main` ที่ `915c70c`) ลบทิ้งได้
- [ ] **build + test ด้วย JDK 8 ใน Docker** ห้าม bind mount repo ตรง ๆ เพราะ resource 5,207 ไฟล์ทำให้ช้ามาก:
  ```bash
  docker rm -f sao-gis-build
  MSYS_NO_PATHCONV=1 docker create --name sao-gis-build -v sao-gis-m2:/root/.m2 -w /sao-gis maven:3.8.8-eclipse-temurin-8 mvn -B -ntp clean package
  cd /c/Users/DaySz/Desktop/SAO && tar -c --exclude=sao-gis/.git --exclude=sao-gis/target sao-gis | docker cp - sao-gis-build:/
  docker start -a sao-gis-build
  docker rm sao-gis-build
  ```
- [ ] **ยืนยันว่าเทสต์ล็อกพฤติกรรมได้จริง:** รันเทสต์ใหม่กับโค้ด `main` ก่อน refactor → ต้องผ่าน · รันกับโค้ดที่ refactor → ต้องผ่านเหมือนกัน
- [ ] **commit:** 1 commit ต่อ 1 task (เมื่อเจ้าของสั่งเท่านั้น)
- [ ] **ยืนยันผล:** หลัง Sonar scan รอบใหม่ S3776 ทั้ง 2 จุดต้องหาย และไม่มี issue ใหม่ใน method ที่แตกออกมา
