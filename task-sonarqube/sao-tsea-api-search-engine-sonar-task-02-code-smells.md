# sao-tsea-api-search-engine — งานแก้ SonarQube รอบ 2: Code smells (84 รายการ)

- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-tsea-api-search-engine` · ทำบน branch ที่ checkout อยู่ (อ้างอิง `3f46b08`)
- **ที่มา:** รายการ 84 issue ที่ copy จากหน้า Sonar (2026-11-27) · ไม่มีเลขบรรทัดมาด้วย → จับคู่เองจากโค้ด (เลขบรรทัดด้านล่างเป็นของ `3f46b08`)
- **รอบก่อนหน้า:** [task 01](sao-tsea-api-search-engine-sonar-task-01-critical.md) (Critical + Cognitive Complexity)
- **ประเภท:** maintainability ล้วน · โค้ดจริง 58 · ไฟล์เทสต์ 26
- **สิ่งที่ต้องตัดสินใจก่อนแก้:** กลุ่ม H (regex) เปลี่ยนผลค้นหาคำภาษาอังกฤษ — ดูหัวข้อ "ต้องเลือก"

## สถานะ

- ✅ **รอบเสี่ยงต่ำแก้แล้ว 75/84** (2026-11-27) · **ยังไม่ commit** · 19 ไฟล์ (+98 / −1011 บรรทัด)
  - **โค้ดจริง (11 ไฟล์):** A 12 · B1, B3–B6 รวม 5 · C 2 · D 20 · E 8 · F 2
  - **ไฟล์เทสต์ (8 ไฟล์):** T1–T5 รวม 26
  - **ทำเพิ่มนอกรายการ:**
    - ElasticSearchService L54 log URL แบบต่อ string เหมือน L84 → แก้ด้วยวิธีเดียวกัน (Sonar อาจนับ issue เดียวที่บรรทัดไหนก็ได้ใน 2 บรรทัดนี้)
    - `getIndexes()` return ตรง ๆ แทนการเก็บใส่ตัวแปรแล้ว return กัน S1488 เกิดใหม่
    - ลบ import ที่การแก้ทำให้ไม่ได้ใช้ (`Collectors`, `AlfrescoConfig`, `UserAgentAnalyzer` และ model 3 ตัวใน SearchControllerTest) · import ที่ไม่ได้ใช้อยู่แล้วตั้งแต่ก่อนแก้ คงไว้
- ✅ **เทสต์ทั้งชุด (JDK 17, ตัด `FileUploadSearchIntegrationTest`):** 198/198 ผ่าน · BUILD SUCCESS
  - จำนวนต่อ class เท่าก่อนแก้ทุกตัว (parameterized ยังรันครบทุกกรณี)
  - `SearchServiceApiApplicationTests` ขึ้น context ได้ → Spring สร้าง `SearchController` (constructor ใหม่) และ `LoggingAspect` ได้
- ✅ **เทสต์ golden ทั้ง 4 class ตรงทุกตัวอักษร** (ก๊อปเข้ามารันชั่วคราว แล้วลบออกจาก repo)
- ✅ **รอบเสี่ยงต่ำ commit แล้ว** (`bb0179f`)
- ✅ **B2 แก้แล้ว** (2026-11-27) · **ยังไม่ commit** · `SearchController` ไฟล์เดียว (+1 / −11)
  - ลบ `index`, `q`, `isFullTextSearch`, `advanceHash` + import `DigestUtils`
  - **วัดพฤติกรรมก่อน-หลังด้วยเทสต์ชั่วคราว (ลบแล้ว)** POST `/v1/search/es`:

    | `advance` | ก่อนแก้ | หลังแก้ |
    |---|---|---|
    | ไม่ส่ง / `{}` / `{and:[...]}` | 200 | 200 (เหมือนเดิม) |
    | `null` / `[]` / `"text"` / `5` | throw `JSONException` ก่อนค้นหา (server จริง = 500) | 200 · ค้นหาโดยไม่สนใจ advance |

  - **golden `/es`:** ต่างจากเดิมแค่กรณี "advance is not an object" ตามตารางข้างบน · อีก 7 กรณีตรงทุกตัวอักษร → อัปเดต snapshot ต้นฉบับใน `sao-tsea-local\golden-tests` เป็นพฤติกรรมใหม่แล้ว
  - **เทสต์ทั้งชุด:** 198/198 ผ่าน (นอกจาก golden กรณีข้างบนที่ตั้งใจเปลี่ยน)
- ✅ **G แก้แล้ว** (2026-11-27) · **ยังไม่ commit** (รวมกับ B2) · 4 ไฟล์ใน `verticalslice/fileupload`
  - ลบ `logger.error` ก่อน throw ใน FileContentExtractor, FileStorageService, FileUploadElasticClient ×2
  - FileContentExtractor ไม่เหลือที่ใช้ logger → ลบ field + import (กัน S1068 ใหม่)
  - `FileUploadController` log error + stack trace ใน catch ของ ContentExtraction / FileStorage / ElasticIndex
  - **วัดก่อน-หลังด้วยเทสต์ชั่วคราว (ลบแล้ว):**
    - HTTP status + body ทั้ง 6 กรณี และ exception (class, ข้อความ, cause) ของ service ทั้ง 4 จุด **ตรงเดิมทุกตัวอักษร**
    - ต่างแค่ log: ย้ายจาก service มาที่ controller
    - กรณีแกะไฟล์ไม่ได้ (422) และ ES ตอบ non-2xx (502) **ตอนนี้มี stack trace ใน log ด้วย** (เดิมไม่มี / มีแค่บรรทัด status)
    - `searchByFileName` ไม่ log เองแล้ว · ไม่มีโค้ดจริงเรียก (มีแค่เทสต์) จึงไม่กระทบ
  - **เทสต์ทั้งชุด + golden:** 198/198 ผ่าน (+ เทสต์ชั่วคราว 1)
- ✅ **B2 + G commit แล้ว** (`0be9493`)
- ✅ **H แก้แล้วด้วยวิธี B** (2026-11-27) · **ยังไม่ commit** · `SearchService` ไฟล์เดียว (+18 / −3)
  - `SEARCH_TOKEN = [()]|[^\s()]+` ตัดคำ แล้ว `GLUED_OPERATOR = (?i)(AND|OR|NOT)(?!\w)(.+)` แยก operator ที่ติดคำซึ่งไม่ใช่ a-z/0-9/_ (เช่นคำไทย) ออก
  - ไม่มีทางเลือกใน regex ที่ซ้อนกันแล้ว · compile pattern ครั้งเดียวเป็น constant (เดิม compile ทุกครั้งที่ค้นหา)
  - **golden ใหม่ `tokenizeSearchText` (38 กรณี บันทึกจากโค้ดเดิม):**
    - 26 กรณีไทย / operator (เว้นวรรค, ติดคำไทย, ติดวงเล็บ, `|`, key:value, wildcard) **ตรงเดิมทุกตัวอักษร**
    - 12 กรณีที่เปลี่ยนตามตั้งใจ: `oracle` → `(oracle OR database)` (เดิม `or (acle OR ACLE-SYN)`), `order`, `Notebook`, `android`, `ORDER`, `nothing`, `ANDx`, `order_no:123`, `OR_x`, `OR1` ไม่ถูกหั่นแล้ว
    - กรณีขอบ: `ORNOTงบ` / `ORORงบ` (operator 2 ตัวติดกันแล้วติดคำไทย) ไม่ถูกแยกแล้ว เพราะตัวที่ตามหลัง operator ตัวแรกเป็นตัวอักษรอังกฤษ
  - **golden `expandSearchText` เดิม:** เปลี่ยนบรรทัดเดียว `orange notebook android` (เดิม `or ange not ebook and roid`)
  - golden อื่นตรงหมด (`searchFromES`, `constructAlfrescoSearchBody`, `getSuggestions`, `getSynonyms`, `handleAdvancedCriteria`, controller, LoggingAspect) · unit test 198/198 ผ่าน
  - อัปเดต snapshot ต้นฉบับ (`tokenizeSearchText`, `expandSearchText`) ใน `sao-tsea-local\golden-tests` แล้ว
  - **เตรียมย้อนไว้แล้ว (เจ้าของสั่งให้จำของเดิม):** `C:\Users\DaySz\Desktop\SAO\sao-tsea-local\revert\`
    - `SearchService.before-H.java` (ไฟล์เดิมทั้งไฟล์ = `0be9493`) · `H-tokenizer.patch` (ตรวจแล้วว่า reverse ได้) · `README.md` (วิธีย้อน 3 แบบ)
    - snapshot golden เดิม: `tokenizeSearchText.before-H.txt`, `expandSearchText.before-H.txt`
- 🎉 **ครบ 84/84** หลัง commit H แล้วรอ Sonar scan รอบใหม่

## สรุปตามกลุ่ม (รวม 84)

| กลุ่ม | เรื่อง | Rule | จำนวน | ไฟล์ | ความเสี่ยง | เฟส |
|---|---|---|---|---|---|---|
| A | โค้ดที่ comment ทิ้งไว้ | S125 | 12 | SearchController 4 · SearchService 5 · ElasticSearchService 1 · FormSearchTemplateMapper 2 | ไม่มี | 1 |
| B | field / ตัวแปร / parameter ที่ไม่ได้ใช้ | S1068 / S1854 / S1172 | 9 | SearchController 5 · ElasticSearchController 1 · SearchService 2 · LoggingAspect 1 | ต่ำ (ดูหมายเหตุ B2) | 1 |
| C | catch ว่าง | S108 | 2 | SearchController `/suggestions` | ไม่มี (ใส่ comment) | 1 |
| D | การเขียน log | S2629 / S3457 / S2130 / S106 | 20 | SearchService 9 · ActivityLogService 5 · ElasticSearchService 4 · FormSearchTemplateController 2 | ต่ำมาก (log เท่านั้น) | 1 |
| E | `collect(Collectors.toList())` → `toList()` | S6204 | 8 | ElasticSearchController 2 · WordDictionaryController 2 · SearchController 1 · SearchService 3 | ต่ำ (ตรวจแล้วไม่มีที่ไหนแก้ list ต่อ) | 1 |
| F | `extends ResponseModel` ไม่ระบุ type | S3740 | 2 | ResponseLawModel · ResponseOCRModel | ไม่มี (2 class นี้ไม่มีโค้ดจริงใช้) | 1 |
| G | log แล้ว throw ซ้ำ | S2139 | 4 | FileContentExtractor 1 · FileStorageService 1 · FileUploadElasticClient 2 | ต่ำ (ย้ายที่ log) | 2 |
| H | regex มีทางเลือกซ้ำซ้อน | S5855 | 1 | SearchService `tokenizeSearchText` | ⚠ **เปลี่ยนผลค้นหา** | ต้องเลือก |
| T1 | โค้ดที่ comment ทิ้งไว้ในเทสต์ | S125 | 11 | ElasticSearchControllerTest 6 · ElasticSearchServiceTest 1 · SearchServiceTest 4 | ไม่มี | 3 |
| T2 | ตัวแปรในเทสต์: ไม่ได้ใช้ / ชื่อทับ field | S1068 / S1854 / S1117 | 8 | ElasticSearchControllerTest 2 · FormSearchTemplateControllerTest 2 · SearchControllerTest 1 · ElasticSearchServiceTest 3 | ไม่มี | 3 |
| T3 | รวมเทสต์ซ้ำเป็น parameterized | S5976 | 4 | FileContentExtractorTest 2 · ElasticSearchRequestTest 1 · SearchServiceTest 1 | ไม่มี (จำนวนกรณีเท่าเดิม) | 3 |
| T4 | lambda ใน `assertThrows` เรียกหลาย method | S5778 | 2 | FileUploadElasticClientTest | ไม่มี | 3 |
| T5 | เทสต์ 2 ตัวเหมือนกันทุกบรรทัด | S4144 | 1 | SearchServiceTest | ไม่มี | 3 |
| | **รวม** | | **84** | | | |

## รายละเอียด

### A. โค้ดที่ comment ทิ้งไว้ (12)
- **SearchController:** 4 บล็อก
  - L102–258 (122 บรรทัด)
  - L280–297 (8) — cache ผล `/es` ลง Redis
  - L334–338 (3)
  - L470–570 (68) — endpoint `/alfresco` เดิม
- **SearchService:** L110–111, L352–356, L384–388, L420–426, L444/L470
  - L444 `//e.printStackTrace();` อยู่ใน catch — ลบแล้ว catch จะว่าง → ใส่ comment อธิบายแทน กันเกิด S108 ใหม่
- **ElasticSearchService:** L52 (`//logger.debug(... accessToken)`)
- **FormSearchTemplateMapper:** L27, L57 (`//e.printStackTrace();` ใน catch) → แทนด้วย comment อธิบายแบบเดียวกัน
- **ผลกระทบ:** ไม่มี · บล็อกที่ลบยังดูย้อนหลังได้ใน git

### B. ของที่ไม่ได้ใช้ (9)
- **B1 · SearchController `alfrescoConfig`:** ใช้แค่ในบล็อกที่ comment ไว้ (L520) → ลบ field + parameter ของ constructor + import
  - Spring ฉีดค่าผ่าน constructor เอง ไม่มีโค้ดอื่น `new SearchController(...)`
- **B2 · SearchController `/es` ตัวแปร `index`, `q`, `isFullTextSearch`, `advanceHash`:** ใช้แค่ใน Redis key ที่ comment ไว้ → ลบทั้ง 4 + import `DigestUtils`
  - ⚠ **ข้อสังเกตเดียวที่กระทบพฤติกรรม:** บรรทัด `advanceHash` เรียก `getJSONObject("advance")` ซึ่ง throw ถ้า `advance` ไม่ใช่ object (เช่น `null`, array)
    - **ตอนนี้:** request แบบนั้นได้ 500
    - **หลังแก้:** ค้นหาต่อโดยไม่สนใจ advance (`SearchService` ใช้ `optJSONObject` อยู่แล้ว)
    - หน้าเว็บส่ง `advance` เป็น object `{and, or, not}` เสมอ → ผู้ใช้ปกติไม่เจอ
- **B3 · ElasticSearchController `getIndexes()`:** `indexes = new ArrayList<>()` แล้วเขียนทับทันที → ประกาศพร้อมค่าจริงบรรทัดเดียว
- **B4 · SearchService `searchFromES`:** `availableIndexes = new ArrayList<>()` แล้วเขียนทับ → แบบเดียวกับ B3
- **B5 · SearchService `sendBatchForAnalysis(batch, elasticSearchUrl)`:** parameter ไม่ได้ใช้ → ลบ และแก้ 2 จุดที่เรียก
  - เทสต์ที่เรียก method นี้อยู่ในบล็อกที่ comment ไว้ทั้งหมด (T1) จึงไม่ต้องแก้เทสต์
- **B6 · LoggingAspect `userAgentAnalyzer`:** ไม่ได้ใช้ (ใช้ `userAgentAnalyzerWrapper` แทน) → ลบ field + import
  - **ผลพลอยได้:** ไม่ต้องสร้าง UserAgentAnalyzer ตัวที่ 2 ตอน start (ตัวนี้หนัก ใช้ RAM และเวลาหลายวินาที)

### C. catch ว่าง (2)
- SearchController `/suggestions` L79, L95 — อ่าน/เขียน Redis ไม่ได้แล้วค้นหาต่อ
- ใส่ comment ว่า "cache เป็นแค่ตัวเร่ง พังได้ ให้ค้นจาก ES ต่อ" · พฤติกรรมเหมือนเดิม

### D. การเขียน log (20)
- **SearchService (9):**
  - L113, L117, L134: ลบ `.toString()` (SLF4J แปลงให้เองเฉพาะตอน log เปิด) → ข้อความ log เหมือนเดิม
  - L79: ครอบด้วย `if (logger.isDebugEnabled())` + ลบ `.toString()`
    - method นี้ไม่มี endpoint เรียกแล้ว (endpoint `/alfresco` ถูก comment ไว้) → ไม่กระทบตอนรันจริง
  - L437: `queryBody.toString(4)` ครอบด้วย `isDebugEnabled()` → ไม่ต้อง format JSON ทุกครั้งที่ค้นหาตอน debug ปิด
- **ElasticSearchService (4):**
  - L60, L92, L173: `new JSONObject(body).toString(4)` ครอบด้วย `isDebugEnabled()`
    - ถ้า body ไม่ใช่ JSON บรรทัดถัดไป parse ซ้ำอยู่แล้ว → exception และ log error เหมือนเดิม
  - L84: `"Url: {}", a + "...?dropdown=" + index` → ใช้ `{}` แทนการต่อ string · ข้อความเหมือนเดิม
- **FormSearchTemplateController (2):** L71 `"... id: " + id` → `"... id: {}", id` (Sonar นับ 2 rule ที่บรรทัดเดียวกัน)
- **ActivityLogService (5):** `System.err.println` → `logger.error`
  - L72, L75, L102, L105, L127 · เพิ่ม `Logger` ให้ class
  - ข้อความเหมือนเดิม แต่ไปออก log ของแอป (มีเวลา/ชื่อ class) แทน stderr

### E. `Stream.toList()` (8)
- ESController L93, L123 · SearchController L75 · WordDictionaryController L67, L117 · SearchService L297, L594, L634
- `toList()` คืน list ที่แก้ไม่ได้ → ตรวจแล้วทุกจุดแค่ส่งต่อ / อ่าน / serialize ไม่มีที่ไหน `add`/`remove`/`sort` ต่อ
- ไฟล์นี้ใช้ `.toList()` อยู่แล้วใน `ElasticSearchController.getIndexes()` (Java 17)

### F. Generic (2)
- `ResponseLawModel extends ResponseModel` → `extends ResponseModel<LawModel>` · `ResponseOCRModel` → `<OCRModel>`
- 2 class นี้ถูกอ้างแค่ใน import และบล็อกที่ comment ไว้ → ไม่กระทบตอนรัน

### G. log แล้ว throw ซ้ำ (4)
- FileContentExtractor L74 · FileStorageService L52 · FileUploadElasticClient L65, L133
- **วิธีแก้:** ลบ `logger.error` ใน service ที่ throw ต่อ แล้วไป log ที่ `FileUploadController` ใน catch ของ exception แต่ละตัว (ตอนนี้ catch พวกนี้ไม่ log เลย)
- **ผลกระทบ:**
  - status code และข้อความที่ตอบกลับเหมือนเดิม
  - stack trace ยังอยู่ใน log แต่ชื่อ logger เปลี่ยนเป็น `FileUploadController`
  - L53/L123 ใน FileUploadElasticClient (log status แล้ว throw exception ใหม่) Sonar ไม่ได้แจ้ง → คงไว้

### H. regex ซ้ำซ้อน (1) — ⚠ ต้องเลือก
- `tokenizeSearchText` ใช้ `(?i)AND|OR|NOT|\(|\)|[^\s()]+` → `AND|OR|NOT` ซ้ำกับ `[^\s()]+` ตามที่ Sonar ว่า
- **แต่ลบแล้วผลเปลี่ยน** เพราะ regex เดิมตัดคำอังกฤษที่ขึ้นต้นด้วย and / or / not (ไม่สนตัวพิมพ์) ทดสอบจริงด้วย JDK 17:

| คำค้น | ตอนนี้ | ถ้าลบ `AND\|OR\|NOT` |
|---|---|---|
| `oracle` | `or` `acle` | `oracle` |
| `order report` | `or` `der` `report` | `order` `report` |
| `Notebook` | `Not` `ebook` | `Notebook` |
| `android` | `and` `roid` | `android` |
| `(a OR b) AND NOT c` | เหมือนกัน | เหมือนกัน |
| `งบประมาณ OR ภาษี` | เหมือนกัน | เหมือนกัน |

- **สรุป:** คำไทยและ operator ปกติไม่เปลี่ยน · คำอังกฤษที่ขึ้นต้นด้วย and/or/not จะค้นได้ถูกต้องขึ้น (ตอนนี้ `oracle` กลายเป็นค้น "or" หรือ "acle")
- **ทางเลือก:**
  1. **แก้ตาม Sonar** (แนะนำ) — ได้ผลค้นหาที่ถูกต้อง แต่ผลค้นหาคำอังกฤษกลุ่มนี้จะต่างจากเดิม
  2. **ไม่แก้ / mark ใน Sonar ว่า Won't fix** — พฤติกรรมเดิมทุกอย่าง

### T. ไฟล์เทสต์ (26) — ไม่ถูก deploy (Dockerfile build ด้วย `-DskipTests`)
- **T1 (11):** ลบบล็อกที่ comment ไว้
  - ElasticSearchControllerTest L129–212 (6 บล็อก)
  - ElasticSearchServiceTest L350–506
  - SearchServiceTest L574–604, L625–654, L657–760, L798–874
- **T2 (8):**
  - ElasticSearchControllerTest: field `elasticSearchController` ไม่ได้ใช้ + `configMapping` L58 ไม่ได้ใช้
  - FormSearchTemplateControllerTest L156, L181: ตัวแปร `mockJwt` ชื่อทับ field → เปลี่ยนชื่อ
  - SearchControllerTest L178: `apiResponse` ไม่ได้ใช้
  - ElasticSearchServiceTest L89, L131, L166: ตัวแปร `elasticSearchService` ชื่อทับ field → เปลี่ยนชื่อ
- **T3 (4):** รวมเป็น `@ParameterizedTest` จำนวนกรณีเท่าเดิม
  - FileContentExtractorTest: txt/html/excel (ไม่ว่าง) และ pdf/docx/pptx (ไม่ null)
  - ElasticSearchRequestTest: `testAuthentication*` 6 ตัว
  - SearchServiceTest: `testApplyMatchType_*`
- **T4 (2):** FileUploadElasticClientTest L107/L116/L176 — สร้าง `sampleDoc()` นอก lambda ให้ lambda เหลือแค่การเรียกที่คาดว่า throw
- **T5 (1):** SearchServiceTest `..._withNullAdvancedConditions` เหมือน `..._withoutAdvancedConditions` ทุกบรรทัด → ให้ส่ง `"advance": null` จริงตามชื่อเทสต์

## ลำดับที่แนะนำ

| เฟส | กลุ่ม | จำนวน | ทำไม |
|---|---|---|---|
| 1 | A–F | 53 | ไม่เปลี่ยนผลลัพธ์ (ยกเว้น B2 กรณี advance ผิดรูป) |
| 2 | G | 4 | ย้ายที่ log ของ file upload |
| 3 | T1–T5 | 26 | แตะแค่เทสต์ |
| — | H | 1 | รอเลือก |

## วิธีทดสอบ (ทำก่อน-หลังแก้)
- **เทสต์ golden (เก็บนอก repo ที่ `sao-tsea-local\golden-tests\`)** ก๊อปเข้ามาชั่วคราว แล้วรันกับโค้ดก่อนแก้ + หลังแก้ ต้องตรงทุกตัวอักษร:
  - มีแล้ว: `SearchController /es`, `searchFromES`, `expandSearchText`, `constructAlfrescoSearchBody`, `getSuggestions`, `getSynonyms`, `handleAdvancedCriteria`, `LoggingAspect`
  - **เพิ่ม:** `/suggestions` (กรณี Redis พัง), `ElasticSearchController /summary`, `WordDictionaryController` list, file upload (status + ข้อความเมื่อแต่ละ exception)
- **เทสต์ทั้งชุด:** ใช้ JDK 17 ในเครื่อง และ **ตัด `FileUploadSearchIntegrationTest` ออกทุกครั้ง** (เขียนลง ES ของ prod)
  - `'-Dtest=!FileUploadSearchIntegrationTest' -Dsurefire.failIfNoSpecifiedTests=false`
- **start แอปบนเครื่อง:** ยืนยันว่า Spring สร้าง `SearchController` / `LoggingAspect` ได้หลังเปลี่ยน constructor/field
- เทสต์ golden ไม่เข้า git (ตามที่ตกลงไว้)
