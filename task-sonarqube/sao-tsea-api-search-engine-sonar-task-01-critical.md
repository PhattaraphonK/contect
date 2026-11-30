# sao-tsea-api-search-engine — งานแก้ SonarQube รอบ 1: Critical (35 รายการ)

- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-tsea-api-search-engine` · ทำบน `main` ตรง ๆ (อ้างอิง `dc66518`)
- **Stack:** Spring Boot 3.3 / Java 17 · REST API ค้นหาเอกสาร (Elasticsearch + Oracle + Redis) · ทุก `/v1/**` ต้องมี JWT
- **ที่มา:** รายการ 35 issue ระดับ Critical ที่ copy จากหน้า Sonar (2026-11-25)
- **ขอบเขต:** แก้เฉพาะรายการที่ Sonar แจ้ง · refactor ล้วน → พฤติกรรมและ JSON response ต้องเหมือนเดิม

## สถานะ (2026-11-25)

- ✅ **เฟส 1 เสร็จ (A + B + C = 28)** บน `main` · **ยังไม่ commit** · 7 ไฟล์
  - **A:** แทน literal ด้วย constant ทุกตัวตามจำนวนที่ Sonar แจ้งพอดี (ข้าม comment)
  - **B:** ระบุ type จริงแทน `<?>` · ลบ import `ResponseOCRModel` ที่กลายเป็นไม่ได้ใช้
  - **C:** ลบ `@Async` จาก `sendLogToQueue` (พฤติกรรมเหมือนเดิม)
- ✅ **build + เทสต์ (JDK 17):** 190/190 ผ่าน (ไม่นับ `FileUploadSearchIntegrationTest` ดูด้านล่าง)
- ✅ **เฟส 1 commit + push แล้ว** (`7255720`) · Sonar รอบใหม่เหลือ 7 = เฟส 2 ทั้งหมด
- ✅ **เฟส 2 (D = 7 method) refactor เสร็จ** บน `main` · **ยังไม่ commit** · 3 ไฟล์หลัก
  - **เทสต์ golden ใหม่ 3 ชุด** (`SearchServiceGoldenTests`, `LoggingAspectGoldenTests`, `SearchControllerEsGoldenTests`) + snapshot 7 ไฟล์ใน `src/test/resources/golden/`
    - บันทึกจากโค้ด**ก่อน** refactor (`-Dgolden.record=true`) และรันซ้ำแล้วผลนิ่ง
  - **build + เทสต์ (JDK 17 ในเครื่องผ่าน `mvnw`):** 197/197 ผ่าน · golden ตรงทุกตัวอักษร → พฤติกรรมไม่เปลี่ยน
  - **เปลี่ยนเล็กน้อย:**
    - `expandSearchText` ลบ flag `isAddWhildCard` (false ตายตัว) และ `addWildcard` ที่ไม่เคยถูกเรียก
    - map `LawModel`/`OCRModel` ไม่ได้ → `logger.error` แทน `printStackTrace`
  - **รันบนเครื่องแล้ว:** API (`search-api-phase2.jar`, config UAT) `localhost:8081` + หน้าเว็บ `localhost:4200` · ES UAT ยังเข้าไม่ได้ → ค้นหายังได้ 0
  - **commit + push แล้ว** (`cbc2348`) · เทสต์ golden **ไม่ได้ commit** (เจ้าของเลือกเอาเฉพาะโค้ด) → เก็บไว้ที่ `C:\Users\DaySz\Desktop\SAO\sao-tsea-local\golden-tests\`
- ⚠ **จับคู่ผิด 1 ตัว:** issue complexity **16** คือ `SearchService.searchFromES` (บรรทัด 279) **ไม่ใช่ `getSynonyms`**
  - `getSynonyms` ไม่เกิน 15 อยู่แล้ว แต่ถูก refactor ไปด้วยใน `cbc2348` (ไม่เสียหาย เพราะ golden ยืนยันผลเหมือนเดิม)
  - Sonar หลัง `cbc2348` จึงยังแจ้ง `searchFromES`
- ✅ **แก้ `SearchService.searchFromES` (16 → ~10):** ย้าย if ซ้อน and/or/not ไปเป็น `applyAdvancedGroups` · **ยังไม่ commit**
  - เพิ่ม golden `SearchServiceSearchFromEsGoldenTests` (10 กรณี: body ที่ส่งไป ES + ค่าที่คืน) บันทึกก่อนแก้ → หลังแก้ตรงทุกตัวอักษร
  - เทสต์ทั้งชุด 191/191 ผ่าน · เก็บ golden ตัวใหม่ไว้นอก repo ตามเดิม

> ⚠ **ห้ามรันเทสต์ทั้งชุดแบบปกติ:** `pom.xml` ตั้ง `es.integration=true` ไว้ตลอด ทำให้ `FileUploadSearchIntegrationTest` รันทุกครั้ง และเทสต์นี้**เขียนเอกสารลง ES ของ prod** (อ่าน `application-prod.yml`)
> - รอบแรกของเราถูก prod ตัดการเชื่อมต่อ จึงไม่มีอะไรถูกเขียน
> - ทุกครั้งที่รันเทสต์ให้ใส่ `-Dtest='!FileUploadSearchIntegrationTest' -Dsurefire.failIfNoSpecifiedTests=false`

## สรุปตามกลุ่ม (รวม 35)

| กลุ่ม | เรื่อง | Rule | จำนวน | ไฟล์ | ความเสี่ยง | เฟส |
|---|---|---|---|---|---|---|
| A | string ซ้ำ → constant | S1192 | 22 | SearchService 14 · SearchController 5 · FileUploadElasticClient 2 · ElasticSearchService 1 | ไม่มี | 1 |
| B | return type แบบ wildcard `<?>` | S1452 | 5 | FormSearchTemplateController 3 · SearchController 2 | ต่ำ | 1 |
| C | เรียก method `@Async` ผ่าน `this` | S6809 | 1 | ActivityLogService | ต่ำ | 1 |
| D | Cognitive Complexity เกิน 15 | S3776 | 7 | SearchService 5 · SearchController 1 · LoggingAspect 1 | ⚠ กลาง–สูง | 2 |
| | **รวม** | | **35** | | | |

**ลำดับที่แนะนำ:**
- **เฟส 1:** A + B + C (28 รายการ) ทำรวดเดียว เป็นงานกลไก → 1 commit
- **เฟส 2:** D (7 method) ทำทีละ method เขียนเทสต์ล็อกพฤติกรรมเดิมก่อนทุกตัว (แบบรอบ 2 ของ sao-gis) → 1 commit ต่อ method หรือต่อไฟล์

---

## เฟส 1 (28)

### A. String ซ้ำ → constant (22)

| ไฟล์ | literal |
|---|---|
| `SearchService` (14) | `"cm:name"`, `"value"`, `"match"`, `"query"` (7), `"field"` (9), `"prefix"`, `"postfix"`, `"</span>"`, `"fields"`, `"query_string"`, `"default_operator"`, `"order"`, `"sao_date_updated"`, `"terms"` |
| `SearchController` (5) | `"index"`, `"highlight"`, `"_index"` (5), `"sao_text_link"`, `"sao_link"` |
| `FileUploadElasticClient` (2) | `"Content-Type"`, `"application/json"` |
| `ElasticSearchService` (1) | `"value"` |

- **แก้:** `private static final String` ในแต่ละ class · ค่าต้องเหมือนเดิมทุกตัวอักษร
- **ระวัง:** แทนเฉพาะ literal ที่ตรงกันทั้งก้อน · ห้ามแทนส่วนหนึ่งของ string อื่น (เช่น `"query"` ใน `"query_string"`)
- ถ้าทำเฟส 2 ก่อน บางตัวอาจหายไปเองเพราะโค้ดถูกจัดใหม่ · แต่แนะนำทำเฟส 1 ก่อนเพราะ diff ของเฟส 2 จะอ่านง่ายกว่า

### B. Wildcard generic (5)

| จุด | เดิม | แก้เป็น |
|---|---|---|
| `FormSearchTemplateController.create` | `ResponseEntity<?>` | `ResponseEntity<FormSearchTemplate>` |
| `FormSearchTemplateController.update` | `ResponseEntity<?>` | `ResponseEntity<FormSearchTemplate>` (`notFound().build()` ใช้ได้กับ type นี้) |
| `FormSearchTemplateController.search` | `ResponseEntity<?>` | `ResponseEntity<List<FormSearchTemplateDto>>` |
| `SearchController.search` (`/v1/search/suggestions`) | `ResponseEntity<?>` | `ResponseEntity<List<String>>` |
| `SearchController.searchFromES` (`/v1/search/es`) | `ApiResponse<ESResponseModel<?>>` | ระบุ type จริงของรายการผลลัพธ์ (`ResponseModel<Object>`) แทน `?` |

- **ผลกระทบ:** ไม่มีต่อ JSON (Jackson ใช้ type ตอนรัน) · เป็นเรื่องตอน compile
- **ระวัง:** `SearchControllerTest` / `FormSearchTemplateControllerTest` อาจต้องแก้ type ตาม

### C. `@Async` เรียกผ่าน `this` (1)
- **ปัจจุบัน:** `ActivityLogService.logActivity` (`@Async`) เรียก `sendLogToQueue` (`@Async`) ใน class เดียวกัน → Spring proxy ไม่ทำงานกับการเรียกผ่าน `this` → `sendLogToQueue` **รันต่อกันใน thread ของ `logActivity` อยู่แล้ว** (`@Async` ตัวนี้ไม่มีผล)
- **แก้ (แนะนำ):** ลบ `@Async` ออกจาก `sendLogToQueue` → พฤติกรรมตอนรันเหมือนเดิมทุกอย่าง
  - เช็กแล้ว `sendLogToQueue` ไม่มีที่อื่นเรียก (นอกจากเทสต์)
- **ทางที่ไม่แนะนำ:** แยกเป็น bean ใหม่ให้ async จริง → **เปลี่ยนพฤติกรรม** (ส่ง queue พร้อมกับเขียน ES แทนที่จะต่อกัน)

---

## เฟส 2 — Cognitive Complexity (7)

ค่า complexity มาจาก Sonar · method จับคู่จากลำดับบรรทัดในรายการ + คำนวณคร่าว ๆ

| ลำดับ | method | Complexity | เทสต์เดิมที่คุม | ความเสี่ยง |
|---|---|---|---|---|
| 1 | `SearchService.getSynonyms` | 16 | 1 | ต่ำ |
| 2 | `SearchService.constructAlfrescoSearchBody` | 20 | 8 | ต่ำ |
| 3 | `SearchService.handleAdvancedCriteria` | 21 | 14 | กลาง |
| 4 | `SearchService.expandSearchText` | 27 | 1 | กลาง |
| 5 | `SearchService.getSuggestions` | 40 | 7 | กลาง |
| 6 | `LoggingAspect.logExecutionTime` | 40 | 8 | ⚠ สูง (ครอบทุก controller) |
| 7 | `SearchController.searchFromES` (`/v1/search/es`) | 60 | 5 | ⚠ สูง (endpoint ค้นหาหลัก) |

**ลำดับ:** เล็ก → ใหญ่ เพื่อให้ helper ที่แยกออกมาตอนแรก ๆ (เช่น อ่าน synonyms) พร้อมใช้ตอนทำตัวใหญ่

**วิธีทำทุกตัว:**
1. **เขียนเทสต์ "golden" ล็อกผลลัพธ์เดิม:** โดยเฉพาะตัวที่มีเทสต์น้อย (`getSynonyms`, `expandSearchText`, `SearchController.searchFromES`)
2. **รันกับโค้ดเดิมให้ผ่าน**
3. **แตก method:** early return / helper ตามหน้าที่
4. **รันซ้ำ:** ต้องผ่านเหมือนเดิม

### พฤติกรรมที่ต้องคงไว้ (ห้ามเปลี่ยนในรอบนี้)

**`SearchController.searchFromES`**
- `size` ถูกบีบให้อยู่ในช่วง 1..1000
- ถ้า ES ตอบ `_shards.failed > 0` → ตอบ 500 พร้อม `reason` ของ failure ตัวแรก
- แปลงผลตามชื่อ index:
  - `sao_search_ocr_mdm_refdoc` → `LawModel`
  - `sao_search_ocr` → `OCRModel`
  - index อื่น → ส่ง hit ดิบเป็น string
- `sourceUrl` = `sao_text_link` ถ้าไม่มีใช้ `sao_link`
- `updatedTime`: โค้ดเลือก `dateString` จาก updated/created แต่ **parse `sao_date_updated` เสมอ** (ถ้ามีแค่ created จะ parse ไม่ได้ แล้วไม่ใส่ค่า) → คงไว้แบบนี้
- `description` = highlight ทุก field ต่อกันด้วย `", "` ถ้าไม่มี highlight ใช้ `sao_text_summary`
- `buckets` ใส่เฉพาะเมื่อมี `aggregations` **และ** มีผลลัพธ์อย่างน้อย 1 ตัว

**`SearchService.getSuggestions`**
- แต่ละ field ของแต่ละ hit เก็บแค่คำแรกที่มีอักษรตรงกับคำค้น ≥ 2 ตัว
- ส่งไป `_analyze` เป็นชุดตาม `maxToken`
- คำที่เอามาจาก dictionary **ทับค่านับเดิมด้วย 1** (`putAll`)
- เรียงตามจำนวนครั้ง มากไปน้อย · ใช้โครงสร้างข้อมูลเดิม (HashMap) ลำดับของคำที่นับเท่ากันจะได้ไม่เปลี่ยน

**`SearchService.expandSearchText`**
- `|` → `OR`
- ตัดคำตาม regex เดิม
- คำที่เป็น `key:value` ไม่แตะ
- synonyms ต่อเป็น `(คำ OR คำพ้อง …)`
- ตัวแปร `isAddWhildCard` เป็น `false` ตลอด → ผลคือไม่ใส่ `*` · ต้องได้ผลเหมือนเดิม

**`SearchService.handleAdvancedCriteria`**
- ข้ามเงื่อนไขที่ไม่มี `field` หรือ `value`
- `in` → `terms` (OR→`should` / อื่น→`must`) · `not_in` → `must_not`
- อื่น ๆ → `query_string` + wildcard ตาม `match` · `default_operator` เป็น OR/AND ตาม logicType

**`LoggingAspect.logExecutionTime`**
- ผลลัพธ์และ exception ของ controller ต้องผ่านออกไปเหมือนเดิม
- เนื้อหา activity log (field, ค่า) ต้องเหมือนเดิม
- การส่ง log ยังเป็น async ผ่าน `ActivityLogService.logActivity`

### ทดสอบเฟส 2
- [ ] เทสต์ golden ต่อ method → ผ่านกับโค้ดเดิมก่อน แล้วผ่านกับโค้ดใหม่
- [ ] `SearchController.searchFromES`: เทียบ JSON ทั้งก้อนจาก ES response ตัวอย่าง (3 แบบ index + shards failure + ไม่มีผล + มี/ไม่มี highlight)
- [ ] `LoggingAspect`: เทียบ `ActivityLogModel` ที่ส่งเข้า `logActivity` ทุก field (สำเร็จ / exception)

---

## วิธีตรวจหลังแก้ (ทุกเฟส)

- [ ] **build + test ด้วย JDK 17 ใน Docker** (`maven:3.9.6-eclipse-temurin-17` ตาม Dockerfile) · resource มีแค่ 14 ไฟล์ → bind mount ได้
  ```bash
  MSYS_NO_PATHCONV=1 docker run --rm -v "C:/Users/DaySz/Desktop/SAO/sao-tsea-api-search-engine:/app" -v sao-search-m2:/root/.m2 -w /app maven:3.9.6-eclipse-temurin-17 mvn -B -ntp clean package -Dtest='!FileUploadSearchIntegrationTest' -Dsurefire.failIfNoSpecifiedTests=false
  ```
- [ ] **`SearchServiceApiApplicationTests` (`@SpringBootTest`)** อาจต้องต่อ DB/ES/Redis ตอนโหลด context → เช็กตอนรันครั้งแรก
- [ ] **commit ตามเฟส** (เมื่อเจ้าของสั่งเท่านั้น) · ทำบน `main`
- [ ] **ยืนยันผล:** หลัง Sonar scan รอบใหม่ 35 รายการต้องหาย และ**บรรทัดที่แก้ต้องไม่สร้าง issue ใหม่**
  - log ต้องไม่ต่อ string ใน argument
  - catch ต้องไม่ว่าง
  - import / ตัวแปรต้องไม่ค้างแบบไม่ได้ใช้
  - ชื่อ method ใหม่เป็น camelCase

## คำถามที่ต้องตัดสิน

1. ข้อ C ใช้วิธีลบ `@Async` จาก `sendLogToQueue` (พฤติกรรมเหมือนเดิม) ใช่ไหม?
2. จะทำเฟส 1 ก่อนแล้วค่อยเฟส 2 หรือทำรวดเดียว?
