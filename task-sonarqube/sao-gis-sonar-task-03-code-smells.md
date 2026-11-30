# sao-gis — งานแก้ SonarQube รอบ 3: Code smells (114 รายการ)

- **Sonar project:** `sao:gis` — https://codescan-sonarqube.audit.go.th/dashboard?id=sao%3Agis&codeScope=overall
- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-gis` · ทำบน `main` ตรง ๆ (อ้างอิง `abbdf4a`)
- **ที่มา:** รายการ 114 issue ที่ copy จากหน้า Sonar (2026-11-25)
- **รอบก่อนหน้า:** [task 01](sao-gis-sonar-task.md) (InterruptedException) · [task 02](sao-gis-sonar-task-02-cognitive-complexity.md) (Cognitive Complexity)
- **ประเภท:** maintainability ล้วน ไม่มี bug หรือ vulnerability · เกือบทั้งหมดไม่เปลี่ยนพฤติกรรมของแอป

## สถานะ (2026-11-25)

- ✅ **เฟส 1–2 เสร็จ (กลุ่ม A–L = 91 รายการ)** บน `main` · **ยังไม่ commit** · 22 ไฟล์ (+50 / −278 บรรทัด)
- ✅ **build + เทสต์ทั้งชุด (JDK 8):** 103/103 ผ่าน · BUILD SUCCESS
  - 100 เดิม + `UploadIconShpServiceTests` ใหม่ 3
  - เทสต์ google 3 ตัวรวมเป็น parameterized 1 ตัว แต่ยังรัน 3 ค่าเหมือนเดิม
- ✅ **`UploadIconShpServiceTests` ผ่านกับโค้ดเดิม (`File.delete`) ด้วย** → ตอบ 404 / 200 / 500 เหมือนเดิม
- ✅ ลบ import ที่กลายเป็นไม่ได้ใช้หลังแก้ (TokenService, FilterCheck, AuthenService, Database, annotation ของ controller) กันเกิด issue ใหม่
- ✅ **เฟส 1–2 commit + push แล้ว** (`d796d72`) · Sonar scan รอบใหม่เหลือ 26 รายการ = เฟส 3 (23) + 3 ตัวที่เกิดจากการแก้เฟส 1–2 เอง:
  - `ApiController` log ต่อ string ใน argument ×2
  - `FilterCheck.doFilter` catch ว่างหลังลบ comment
  - แก้แล้วทั้ง 3

### รอบ 26 รายการ (หลัง `d796d72`)
- ✅ **แก้ครบ 26** บน `main` · **ยังไม่ commit**
  - **M (17):** field injection → constructor ใน 7 class · แก้เทสต์ `InterruptedSleepTests`, `DataInHomeServiceGoldenTests` ให้ส่ง mock เข้า constructor
  - **N (6):** แยก try ซ้อนเป็น method
    - `ApiController`: `appendLayerFields`, `writeImage` ×2, `saveUploadedFile`
    - `ExportExcel.writeWorkbook`
    - `SaveFileShpService.uploadPointIcon`
  - **อีก 3:** log argument ×2, comment ใน catch ว่าง
- ✅ **build + เทสต์ทั้งชุด (JDK 8):** 105/105 ผ่าน (+`SaveFileShpServiceIconTests` 2 เคส · ผ่านกับโค้ดเดิม `d796d72` ด้วย)
- ✅ **start แอปจริงบนเครื่อง (ต่อ UAT):** ขึ้นใน 13 วินาที ไม่มี error เรื่อง dependency/wiring
  - `/gis/` → 302 ไป Keycloak
  - `/gis/sld/...` → 200
  - `/gis/auth` → 302 กลับหน้าแรก
- ⏳ **ให้เจ้าของลองผ่าน UI:** login → เมนู layer → หน่วยรับตรวจ → logout

## สรุปตามกลุ่ม (รวม 114)

| กลุ่ม | เรื่อง | Rule (โดยประมาณ) | จำนวน | ไฟล์หลัก | ความเสี่ยง | เฟส |
|---|---|---|---|---|---|---|
| A | โค้ดที่ comment ทิ้งไว้ | S125 | 48 | SaveFileShp 12 · Oracle 8 · Api 7 · Authen 5 · pom 2 · อื่น ๆ | ไม่มี | 1 |
| B | `System.out` → logger | S106 | 6 | Api 5 · ExportExcel 1 | ไม่มี | 1 |
| C | ใช้ HashMap แบบไม่ระบุ type (raw generic) | S3740 | 8 | DataInHome 6 · AppController 2 | ไม่มี | 1 |
| D | `@ResponseBody` ซ้ำซ้อน / ควรเป็น `@RestController` | S6833 / S6837 | 3 | ExcelFilePolygon · ProjectExport · SldController | ไม่มี | 1 |
| E | parameter ไม่ได้ใช้ใน `Database` (method ว่างที่ Oracle override) | S1172 | 4 | db/Database | ไม่มี | 1 |
| F | block ว่าง | S108 | 3 | Api · Database · SaveFileShp | ไม่มี (เพิ่ม log/comment) | 1 |
| G | `Class.forName` ของ JDBC driver ไม่จำเป็น | S4925 | 2 | db/Oracle | ต่ำมาก | 1 |
| H | รวม `if` ซ้อนเป็นอันเดียว | S1066 | 3 | Api 1 · SaveFileShp 2 | ต่ำมาก | 1 |
| I | เทสต์: `Thread.sleep` ในเทสต์ / ควรรวมเป็น parameterized | S2925 / S5976 | 2 | InterruptedSleepTests · ApiControllertests | ไม่มี (แตะแค่เทสต์) | 1 |
| J | กำหนดค่าตัวแปรแล้วไม่ใช้ (useless assignment) | S1854 / S1481 | 10 | Api 4 · FilterCheck · HttpCookie · TokenService · Authen · DataInHome · SaveFileShp | ⚠ ต่ำ (ห้ามลบตัว call) | 2 |
| K | parameter `response` ไม่ได้ใช้ใน `FilterCheck.getAuthentication` | S1172 | 1 | security/FilterCheck | ต่ำ (เปลี่ยน signature) | 2 |
| L | ใช้ `Files.delete` แทน `File.delete` | S4042 | 1 | UploadIconShpService | ต่ำ | 2 |
| M | field injection → constructor injection | S6813 | 17 | Api 4 · Auth 3 · Authen 3 · App 2 · WebSecurityConfig 2 · SaveFileShp 2 · DataInHome 1 | กลาง | 3 |
| N | try ซ้อนใน try → แยก method | S1141 | 6 | Api 4 · ExportExcel 1 · SaveFileShp 1 | กลาง | 3 |
| | **รวม** | | **114** | | | |

## ลำดับที่แนะนำ

| เฟส | กลุ่ม | จำนวน | ทำไมก่อน | commit |
|---|---|---|---|---|
| **1** | A–I | 79 | กลไกล้วน ไม่เปลี่ยนพฤติกรรม · ลบโค้ดตายออกก่อนทำให้เฟสถัดไปอ่านง่ายและ diff เล็กลง | 1–2 commit (แยก "ลบ comment" ออกจากที่เหลือจะ review ง่าย) |
| **2** | J–L | 12 | เล็ก แต่ต้องระวังทีละจุด (ดู ⚠ ข้างล่าง) | 1 commit |
| **3** | M–N | 23 | แตะทุก controller/service และต้องแก้เทสต์ตาม · ต้องรันแอปจริงเช็กว่า Spring wiring ยังขึ้น | 1 commit ต่อกลุ่ม |

**ทดสอบทุกเฟส:** build + เทสต์ทั้งชุด (JDK 8) ต้องผ่าน 100/100 · เทสต์ล็อกพฤติกรรมจากรอบ 2 (`FilterCheckAuthenticationTests`, `DataInHomeServiceGoldenTests`) และรอบ 1 (`InterruptedSleepTests`) ช่วยคุม method ที่แตะซ้ำ

---

## เฟส 1 — กลไกล้วน (79)

### A. ลบโค้ดที่ comment ทิ้งไว้ (48)
- **ลบเฉพาะโค้ด** ที่ comment ไว้ · comment ที่เป็นคำอธิบายจริงให้เก็บไว้
- **pom.xml (2):** dependency `ojdbc7` และ `slf4j` ที่ comment ไว้ · ไม่กระทบ build

### B. `System.out` → logger (6)
- ใช้ `logger` ที่แต่ละ class มีอยู่แล้ว (`LoggerFactory.getLogger`)
- ระดับ log: ข้อความ debug เดิม → `logger.debug` · ข้อความที่บอกเหตุการณ์ (เช่น ลบ icon) → `logger.info`
- ⚠ อย่า log ข้อมูลส่วนตัวหรือค่าลับ ให้ log แค่ชื่อไฟล์ หรือ id

### C. Raw generic `HashMap` (8)
- เปลี่ยน `HashMap` เป็น `HashMap<String, Object>` ใน `AppController` และ `DataInHomeService` (`getHomeData`, `getLayer`, `getTokenEX`)
- Thymeleaf อ่านจาก model เหมือนเดิม · เทสต์เดิมที่ใช้ `HashMap` เปล่า compile ได้ (อาจมีแค่ warning)

### D. Annotation ของ controller (3)
- `ExcelFilePolygon`, `ProjectExportController` เป็น `@RestController` อยู่แล้ว → ลบ `@ResponseBody()` ที่ซ้ำ
- `SldController`: `@Controller` + `@ResponseBody` → `@RestController` · มี method เดียว response เหมือนเดิม (`text/xml`)

### E. `Database` — parameter ไม่ได้ใช้ (4)
- `connect`, `testConnection`, `query_file`, `getView` ใน `Database` เป็น method ว่างที่ `Oracle` override ทั้ง 4 ตัว
- **แก้:** เปลี่ยนเป็น `abstract` (ไม่มี body → ไม่มี parameter ที่ไม่ได้ใช้)
- ไม่มีใครสร้าง `Database` ตรง ๆ (ใช้ `new Oracle()` ที่ `ApiController.mdm_location` จุดเดียว) → ไม่กระทบ

### F. Block ว่าง (3)
- `Database.insert` catch ว่าง → `logger.error` · (method นี้ไม่มีใครเรียกแล้ว ยกเว้นในโค้ดที่ comment ไว้)
- `ApiController` / `SaveFileShpService` → เติม log หรือ comment อธิบายว่าทำไมว่าง ตามบริบท

### G. `Class.forName("oracle.jdbc.driver.OracleDriver")` (2)
- ojdbc8 ลงทะเบียน driver เองตาม JDBC 4 อยู่แล้ว → ลบได้
- ทดสอบ: `/gis/api/v1/mdm_location` ยังคืนรายการหน่วยรับตรวจ (ต้องต่อ Oracle UAT)

### H. รวม `if` ซ้อน (3)
- เช่น `ApiController.EditIconFile`: `if (fileIcon != null && !fileIcon.isEmpty()) { if (getOriginalFilename() != null) …` → รวมเป็น `&&` เดียว · ลำดับการเช็กต้องเหมือนเดิม (short-circuit กัน NPE)

### I. เทสต์ (2)
- `InterruptedSleepTests`: ลูปรอใช้ `Thread.sleep(5)` → เปลี่ยนเป็น `worker.join(5)` (รอแบบเดียวกันแต่ไม่ใช่ sleep)
- `ApiControllertests`: เทสต์ 3 ตัวที่ต่างกันแค่ input → `@ParameterizedTest` (`junit-jupiter` ใน pom มี params อยู่แล้ว)

---

## เฟส 2 — ต้องระวังทีละจุด (12)

### J. Useless assignment (10)

| จุด | แก้ | ⚠ ข้อห้าม |
|---|---|---|
| `ApiController` `response` ×2, `data` | ลบแค่ตัวแปร | **ต้องคง call `Unirest…asString()` / `un.postEs(…)`** ไว้ เพราะนั่นคือการเขียน/ลบใน ES จริง |
| `ApiController` `orgFileName` | ลบบรรทัด | — |
| `SaveFileShpService` `response` (step2SaveES) | ลบแค่ตัวแปร | ต้องคง PUT ไป ES |
| `AuthenService` `responsedata` | ลบแค่ตัวแปร | ต้องคง POST log login ไป `gis_log` |
| `TokenService.readtoken` `subject` | ลบแค่ `claims.getSubject()` | ⚠ **ห้ามลบ `parseClaimsJws(jwt)`** — นั่นคือการตรวจลายเซ็น JWT · ถ้า `claims` กลายเป็นตัวแปรไม่ได้ใช้ ให้คง call ไว้ (ไม่ assign) |
| `FilterCheck.doFilter` `rs` | ลบบรรทัด | — |
| `HttpCookie.add_cookie` `us_id = null` | ลบบรรทัด | — |
| `DataInHomeService.getHomeData` `m = …` | เรียก `getLayer(m); getTokenEX(m);` โดยไม่ assign | ทั้งสอง method คืน map ตัวเดิม → ผลเหมือนเดิม |

### K. `FilterCheck.getAuthentication(request, response)` — `response` ไม่ได้ใช้ (1)
- ลบ parameter → แก้ผู้เรียก: `doFilter`, `SecurityTests`, `FilterCheckAuthenticationTests`
- เป็น `public` แต่ไม่มีโค้ดนอก repo เรียก

### L. `UploadIconShpService.deleteFile` → `Files.delete` (1)
- **พฤติกรรมเดิม:**
  - ไม่มีไฟล์ → 404 `File not found`
  - ลบสำเร็จ → 200
  - ลบไม่ได้ → 500 `Failed to delete file`
- **แก้:** ใช้ `Files.delete(path)` ใน try · `IOException` → 500 ข้อความเดิม (+ log สาเหตุ) · คงการเช็ก `exists` → 404 ไว้
- ทดสอบ: เพิ่มเทสต์ 3 กรณี (ไม่มีไฟล์ / ลบได้ / ลบไม่ได้) ด้วยโฟลเดอร์ชั่วคราว

---

## เฟส 3 — โครงสร้าง (23)

### M. Field injection → constructor injection (17)
- **แก้:** `@Autowired` ที่ field → `private final` + constructor · field `@Value` ไม่ต้องแตะ (Sonar ไม่ได้แจ้ง)
- **class ที่แตะ:**
  - `ApiController` (4)
  - `AuthController` (3)
  - `AuthenService` (3)
  - `AppController` (2)
  - `WebSecurityConfig` (2)
  - `SaveFileShpService` (2)
  - `DataInHomeService` (1)
- **ต้องแก้เทสต์ตาม:**
  - `InterruptedSleepTests` (`new ApiController()`, `new SaveFileShpService()`) และ `DataInHomeServiceGoldenTests` (`new DataInHomeService()`) → ส่ง mock เข้า constructor แทน `setField`
  - `@InjectMocks` / `@WebMvcTest` + `@MockBean` รองรับ constructor injection อยู่แล้ว
- ⚠ **ความเสี่ยง:**
  - ถ้ามี dependency วนกัน (A ต้องใช้ B, B ต้องใช้ A) แอปจะ start ไม่ขึ้น ตอนนี้ยังไม่เห็น แต่ต้องยืนยันด้วยการ start แอปจริง
  - `WebSecurityConfig` เรียก Keycloak ตอน start → ต้องเช็กว่ายัง redirect ไป login ได้
- **ทดสอบ:** start แอปบนเครื่อง (ต่อ UAT) → login → หน้าแรก → logout

### N. try ซ้อน → แยก method (6)
- `ApiController` (4) · `ExportExcel` (1) · `SaveFileShpService.saveFileShp` (1: try อัปโหลด icon ข้างใน)
- **แก้:** ย้าย try ข้างในออกเป็น private method ที่ชื่อบอกหน้าที่ · ต้องคงพฤติกรรม "error ข้างในถูกกลืน แล้วทำงานต่อ" ไว้ตามเดิม
- **ทดสอบ:**
  - เทสต์เดิมของ `ApiControllerTests` (26) และ `SaveFileShpServiceTests`
  - เพิ่มเคส "ข้างในพัง ข้างนอกยังทำต่อ" ให้ทุกจุดที่แยก

---

## วิธีตรวจหลังแก้ (ทุกเฟส)

- [ ] **build + test ด้วย JDK 8 ใน Docker** (tar เข้า container ไม่ bind mount) · ต้องผ่านทั้งชุด
- [ ] **เฟส 3:** start แอปบนเครื่องต่อ UAT แล้วกดผ่าน UI: login → หน้าแรก (เมนู layer) → logout · ⚠ ห้ามกดนำเข้า/แก้/ลบ layer บน UAT
- [ ] **commit ตามเฟส** (เมื่อเจ้าของสั่งเท่านั้น) · ทำบน `main`
- [ ] **ยืนยันผล:** หลัง Sonar scan รอบใหม่ 114 รายการต้องหาย และไม่มี issue ใหม่

## คำถามที่ต้องตัดสิน

1. จะทำทั้ง 3 เฟสในรอบนี้ หรือเอาเฟส 1–2 ก่อน (91 รายการ ความเสี่ยงต่ำ) แล้วค่อยเฟส 3?
