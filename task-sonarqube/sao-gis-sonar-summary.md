# sao-gis — สรุปงานแก้ SonarQube ทั้งหมด

- **Sonar project:** `sao:gis` — https://codescan-sonarqube.audit.go.th/dashboard?id=sao%3Agis&codeScope=overall
- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-gis` · branch `main` (ทำบน `main` ตรง ๆ ไม่แตก branch)
- **ช่วงเวลา:** 2026-11-25
- **ขอบเขต:** แก้เฉพาะรายการที่ Sonar แจ้ง ไม่แตะเรื่องอื่น
- **หลักการ:** refactor ล้วน → พฤติกรรมของแอปต้องเหมือนเดิมทุกจุด (มีเทสต์ล็อกพฤติกรรมเดิมก่อนแก้ทุกครั้งที่แตะ logic)

## ภาพรวม

| รอบ | เรื่อง | จำนวน | Commit | สถานะ |
|---|---|---|---|---|
| 1 | InterruptedException (S2142) + assert ที่เทียบค่ากับตัวเอง (S5863) | 5 | `915c70c` | ✅ push แล้ว |
| 2 | Cognitive Complexity (S3776) | 2 | `abbdf4a` | ✅ push แล้ว |
| 3a | Code smells เฟส 1–2 (ความเสี่ยงต่ำ) | 91 | `d796d72` | ✅ push แล้ว |
| 3b | Code smells เฟส 3 + 3 ตัวที่เกิดจาก 3a | 26 | — | ⏳ stage แล้ว ยังไม่ commit |
| | **รวม** | **124** | | |

**ผลทดสอบล่าสุด:** build + เทสต์ทั้งชุดด้วย JDK 8 ผ่าน **105/105** · start แอปจริงบนเครื่อง (ต่อ UAT) ขึ้นปกติ

รายละเอียดแผนและการประเมินผลกระทบของแต่ละรอบ:
- [task 01](sao-gis-sonar-task.md)
- [task 02](sao-gis-sonar-task-02-cognitive-complexity.md)
- [task 03](sao-gis-sonar-task-03-code-smells.md)

---

## รอบ 1 — `915c70c` (5 รายการ)

| ไฟล์ | แก้อะไร |
|---|---|
| `service/SaveFileShpService.java` (`step2SaveES`) | `catch (InterruptedException)` → `Thread.currentThread().interrupt()` + log · คง `Thread.sleep(1000)` ไว้ (รอ ES refresh) |
| `controller/ApiController.java` (`deletedata`, `EditIconFile`) | เหมือนข้างบน 2 จุด |
| `security/HttpCookie.java` (`clear_cookie`) | catch ว่าง → `catch (InterruptedException)` + interrupt |
| `test/.../option/UnirestServiceTest.java` | ลบ `assertEquals(data, data)` |

**เทสต์ที่เพิ่ม:** `InterruptedSleepTests` (6)
- interrupt ระหว่าง sleep → method ไม่พัง และ thread ยังรู้ว่าถูก interrupt
- ไม่ interrupt → ยังรอ ≥1 วินาที และยิง request ไป ES path เดิม
- ใช้ HTTP server จำลองบน localhost แทน ES จริง
- พิสูจน์แล้ว: รันกับโค้ดก่อนแก้ → fail 4/4 ตามคาด

## รอบ 2 — `abbdf4a` (2 รายการ)

| ไฟล์ | Complexity | แก้อะไร |
|---|---|---|
| `security/FilterCheck.java` (`getAuthentication`) | 16 → 7 | early return + แยก `isSessionCookie`, `toAuthentication` · คงพฤติกรรม "cookie `x-ds` หลายตัว ตัวท้ายที่อ่านได้ชนะ" |
| `service/DataInHomeService.java` (`getLayer`) | 71 → ≤4 ต่อ method | แยก `toLayerModel`, `addToLayer13`, `mergeGroups`, `singleLayerGroup` + helper `textOr`, `append`, `requireText` · ไม่แตะ model / template / ชื่อ key |

**เทสต์ที่เพิ่ม:** เขียนและรันกับโค้ดเดิมก่อน refactor (39/39 ผ่าน) แล้วค่อย refactor
- `FilterCheckAuthenticationTests` (10)
- `DataInHomeServiceGoldenTests` (5) — ครบ 13 กลุ่ม + กลุ่มอื่น + ไม่มีกลุ่ม + field ว่าง · เช็กทุก field และลำดับกลุ่ม

**ทดสอบผ่าน UI แล้ว:** login → หน้าแผนที่ → เมนู layer ทำงานปกติ

## รอบ 3a — `d796d72` (91 รายการ)

| กลุ่ม | จำนวน | แก้อะไร |
|---|---|---|
| โค้ดที่ comment ไว้ | 48 | ลบใน 14 ไฟล์ + `pom.xml` (dependency `ojdbc7`, `slf4j` ที่ comment ไว้) |
| `System.out` → logger | 6 | `ApiController` 5, `ExportExcel` 1 |
| Raw generic | 8 | `HashMap` → `HashMap<String, Object>` ใน `AppController`, `DataInHomeService` |
| Annotation controller | 3 | ลบ `@ResponseBody` ซ้ำใน `ExcelFilePolygon`, `ProjectExportController` · `SldController` → `@RestController` |
| Parameter ไม่ได้ใช้ใน `Database` | 4 | method stub เปลี่ยนเป็น `abstract` (`Oracle` override ครบอยู่แล้ว) |
| Block ว่าง | 3 | เพิ่ม log (`ApiController.search_field`, `Database.insert`, `SaveFileShpService`) |
| `Class.forName` | 2 | ลบใน `Oracle` (ojdbc8 โหลด driver เอง) |
| รวม if ซ้อน | 3 | `ApiController.EditIconFile`, `SaveFileShpService` ×2 · ลำดับเงื่อนไขเหมือนเดิม |
| เทสต์ | 2 | `Thread.sleep` ในเทสต์ → `worker.join` · เทสต์ google 3 ตัว → `@ParameterizedTest` |
| ตัวแปรไม่ได้ใช้ | 10 | ลบเฉพาะตัวแปร **คง call ที่เขียน ES / log login ไว้** · `TokenService` คง `parseClaimsJws` (ตรวจลายเซ็น JWT) |
| Param `response` ไม่ได้ใช้ | 1 | `FilterCheck.getAuthentication(request)` + แก้ผู้เรียก |
| `Files.delete` | 1 | `UploadIconShpService.deleteFile` · ตอบ 404/200/500 เหมือนเดิม |

**เทสต์ที่เพิ่ม:** `UploadIconShpServiceTests` (3) — ผ่านทั้งกับโค้ดเดิม (`File.delete`) และใหม่

## รอบ 3b — ยังไม่ commit (26 รายการ)

| กลุ่ม | จำนวน | แก้อะไร |
|---|---|---|
| Field injection → constructor | 17 | `ApiController` 4 · `AuthController` 3 · `AuthenService` 3 · `AppController` 2 · `WebSecurityConfig` 2 · `SaveFileShpService` 2 · `DataInHomeService` 1 → `private final` + constructor · field `@Value` ไม่แตะ |
| try ซ้อน → แยก method | 6 | `ApiController`: `appendLayerFields`, `writeImage` ×2, `saveUploadedFile` · `ExportExcel.writeWorkbook` · `SaveFileShpService.uploadPointIcon` · คงพฤติกรรม "error ข้างในถูก log แล้วทำงานต่อ" |
| เกิดจากรอบ 3a | 3 | log ต่อ string ใน argument ×2 → `{}{}` · catch ว่างใน `FilterCheck.doFilter` → ใส่ comment |

**เทสต์:**
- แก้ `InterruptedSleepTests`, `DataInHomeServiceGoldenTests` ให้ส่ง mock เข้า constructor
- เพิ่ม `SaveFileShpServiceIconTests` (2) — ผ่านทั้งกับโค้ด `d796d72` และใหม่

**start แอปจริง:** ไม่มี error เรื่อง dependency
- `/gis/` → 302 ไป Keycloak
- `/gis/sld/…` → 200
- `/gis/auth` → 302 กลับหน้าแรก

**ยังเหลือ:** ลองผ่าน UI ด้วย jar `gis-phase3.jar` แล้ว commit + push

---

## เทสต์ที่เพิ่มทั้งหมด

| ไฟล์ | เคส | คุมอะไร |
|---|---|---|
| `InterruptedSleepTests` | 6 | interrupt flag + ยังรอ 1 วิ + path ES (รอบ 1) |
| `FilterCheckAuthenticationTests` | 10 | การอ่าน cookie `x-ds` ทุกกรณี (รอบ 2) |
| `DataInHomeServiceGoldenTests` | 5 | ผลลัพธ์หน้าแรกทุก field (รอบ 2) |
| `UploadIconShpServiceTests` | 3 | `deleteFile` 404/200/500 (รอบ 3a) |
| `SaveFileShpServiceIconTests` | 2 | อัปโหลด icon พังแล้วทำงานต่อ (รอบ 3b) |

จำนวนเทสต์ทั้งชุด: 85 (ก่อนเริ่ม) → **105**

## วิธี build + test

- **build ในเครื่อง:** เครื่องมีแค่ JRE 8 ส่วน JDK 17/19 ใช้กับ Lombok รุ่นที่โปรเจกต์ใช้ไม่ได้ → ต้อง build ใน Docker image `maven:3.8.8-eclipse-temurin-8`
- **ห้าม bind mount repo:** resource 5,207 ไฟล์ทำให้ช้ากว่า 20 นาที → ให้ `tar` เข้า container แล้ว build ข้างใน (~1–2 นาที) · library เก็บใน volume `sao-gis-m2`

```bash
docker rm -f sao-gis-build
MSYS_NO_PATHCONV=1 docker create --name sao-gis-build -v sao-gis-m2:/root/.m2 -w /sao-gis maven:3.8.8-eclipse-temurin-8 mvn -B -ntp -o clean package
cd /c/Users/DaySz/Desktop/SAO && tar -c --exclude=sao-gis/.git --exclude=sao-gis/target sao-gis | docker cp - sao-gis-build:/
docker start -a sao-gis-build
docker cp sao-gis-build:/sao-gis/target/gis-0.0.1-SNAPSHOT.jar <ปลายทาง>   # ถ้าต้องการ jar
docker rm sao-gis-build
```

## วิธีรันบนเครื่องเพื่อลองผ่าน UI (ต่อ UAT)

- **config:** ใช้ `application.properties` ปกติ ซึ่งชี้ UAT อยู่แล้ว (`root.url=http://localhost/gis/`) · Keycloak `sao-uat` ยอม redirect กลับ `http://localhost/gis/auth`
- **โฟลเดอร์:** `C:\Users\DaySz\Desktop\SAO\sao-gis-local\`
  - `jars/` = jar ที่ build แต่ละรอบ
  - `logs/` = log ของแอป
  - `local-test-jwt-secret.txt` = ค่า `GIS_JWT_SECRET` สำหรับทดสอบบนเครื่องเท่านั้น
- **รัน (JRE 8, พอร์ต 80):**
  ```bash
  cd /c/Users/DaySz/Desktop/SAO/sao-gis-local
  export GIS_JWT_SECRET="$(cat local-test-jwt-secret.txt)"
  "/c/Program Files/Java/jre1.8.0_481/bin/java" -jar jars/gis-phase3.jar > logs/app-phase3.log 2>&1
  ```
- **ถ้าเปลี่ยน secret ต้องล้าง cookie:** ลบ cookie `x-ds` ของ `localhost` หรือใช้ Incognito ไม่อย่างนั้นจะเจอ error 500
- ⚠ **ห้ามกดนำเข้า / แก้ / ลบ layer:** ปุ่มพวกนี้เขียนลง ES / GeoServer ของ UAT จริง
- ⚠ **`/gis/auth` บันทึก log login ลง `gis_log` ของ UAT ทุกครั้งที่ถูกเรียก**

## บทเรียนระหว่างทำ

- **แก้แล้วต้องเช็กว่าบรรทัดที่แก้ไม่สร้าง issue ใหม่:** รอบ 3a ทำให้เกิด 3 ตัว
  - log ต่อ string ใน argument
  - catch ว่างหลังลบ comment
  - (กันไว้แล้ว) import / ตัวแปร / mock ที่กลายเป็นไม่ได้ใช้ · ชื่อเทสต์ใหม่ให้เป็น camelCase
- **ลบตัวแปรที่ไม่ได้ใช้ ต้องดูว่า call ทางขวามีผลข้างเคียงไหม** (เขียน ES / log / ตรวจ JWT) ถ้ามี ให้คง call ไว้
- **refactor logic:** เขียนเทสต์ล็อกพฤติกรรม → รันกับโค้ดเดิมให้ผ่าน → แก้ → รันซ้ำ
