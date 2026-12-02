# sao-tsea-web-search-engine — Security Hotspots (6)

- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-tsea-web-search-engine` · branch `main` · อ้างอิง `5279dd9`
- **ที่มา:** รายการที่เจ้าของส่งมา (2026-12-01) · **สถานะ: ✅ 6 ตัวแรก commit แล้ว `33653ba` · ✅ รอบ 2: DoS 2 ตัวแก้แล้ว ยังไม่ commit**
  - **รอบ 2 (scan หลัง `33653ba`):** regex `/<[^>]*>/g` ใน `highlight-text-dynamic-pipe.pipe.ts` 2 จุด (`transformKeyValue` และ `highlightOne`)
    - ช้าจริง: ข้อความ `<` ×20,000 ใช้ 276 ms และ ×40,000 ใช้ 1,148 ms (โตเป็นกำลังสอง) โดยเนื้อหามาจากเอกสารใน ES
    - แก้เป็นฟังก์ชัน `stripTags()` ที่ไล่ด้วย `indexOf` แบบเส้นตรง (×40,000 ใช้ 0 ms)
    - ห้ามเปลี่ยนเป็น `/<[^<>]*>/g` เพราะผลไม่เหมือนเดิม เช่น `a<b<c>d` ของเดิมได้ `ad` แต่ regex ใหม่จะได้ `a<bd`
    - เทียบ `stripTags` กับ regex เดิมด้วยข้อความสุ่ม 300,010 ชุด ตรงทุกชุด · golden 30,024 ชุดได้ตัวเลขเหมือนรอบก่อนทุกตัว · `ng build` ผ่าน · `ng test` 62/64 เท่าเดิม
  - **#4–6 ทาง ก.:** ย้ายการแก้จาก `518061d` มาใส่ในโค้ดปัจจุบัน (ใช้ `git revert` ตรง ๆ ไม่ได้ เพราะ pipe ถูกปรับโครงสร้างไปแล้ว)
    - `highlight` และ `highlightTextDynamic` คืนค่าเป็น string ธรรมดา ให้ Angular sanitize ตอน bind `[innerHTML]` · ไม่เหลือ `bypassSecurityTrust…` ใน `src`
    - ไฮไลต์เปลี่ยนเป็น `<span class="sao-highlight">` และใน `styles.scss` เพิ่ม `.sao-highlight`, `.file_*` (สีเหลือง) และ `.custom-block *` (ฟอนต์ Sarabun 16px)
    - เอกสาร HTML เหลือแค่ `<body>` (ใช้ `DOMParser` ซึ่งเป็น inert ไม่รันอะไร)
    - **เพิ่มจาก `518061d`:** `bodyIfDocument()` ใช้กับทุก field ที่เป็นเอกสาร HTML ทั้งหน้าด้วย ไม่ใช่เฉพาะ field ที่ถูกไฮไลต์ เพราะ golden test เจอว่าถ้าไม่ทำ ข้อความใน `<title>` ของ field ที่ไม่ถูกไฮไลต์จะโผล่ขึ้นมา (sanitizer เก็บข้อความไว้ แต่เดิมเบราว์เซอร์ซ่อนให้)
    - spec ของทีมจาก `518061d` เอากลับมา (`highlight-pipe.spec.ts` และ `highlight-text-dynamic-pipe.pipe.spec.ts` ใหม่) → ผ่านทั้งหมด
  - **golden เทียบกับโค้ดก่อนแก้ 30,024 ชุด → ไม่มีชุดไหนต่างโดยไม่มีเหตุผล**
    - ตรงทุกตัวอักษร (ต่างแค่ marker style → class) 17,636 ชุด
    - เอกสาร HTML ที่ render แล้วข้อความที่มองเห็นและคำที่ไฮไลต์เหมือนกัน 6,390 ชุด
    - error เหมือนกันทั้งคู่ 5,883 ชุด
    - ของเดิม error แต่ของใหม่แสดงได้ 78 ชุด (field ของเอกสาร HTML ที่เป็นตัวเลข ของเดิมเรียก `.includes` บนตัวเลขแล้ว error)
    - พังทั้งคู่ 37 ชุด (คำไฮไลต์เป็นช่องว่างล้วน หรือมี tag อยู่ใน `<em>` ซึ่ง ES ไม่ส่งมาจริง) ของเดิมก็โชว์ข้อความของ tag บนจอเหมือนกัน
    - spec อยู่ที่ `sao-tsea-local\golden-tests\web\zz-golden-a.spec.ts`
  - `tsc` (app + spec) และ `ng build` ผ่าน · CSS ที่ build แล้วมี `.sao-highlight`, `.file_*`, `.custom-block *` ครบ · `ng test` ผ่าน 62/64 (เดิม 49 + spec ของทีม 13) · 2 ตัวที่ fail คือ `CardOrListViewComponent` ซึ่ง fail อยู่แล้วตั้งแต่ก่อนแก้
  - ลบ `highlight-obj-pipe.ts` และ `parse-highlight-pipe.pipe.ts` แล้ว ไม่มีไฟล์ไหนอ้างถึงอีก
  - `tsc` (app + spec) ผ่าน · **build ก่อน/หลังลบได้ bundle เหมือนกันทุกไบต์** (pipe ทั้งสองไม่เคยถูก build เข้าไปอยู่แล้ว) · `ng test` ผ่าน 49/51 เท่าเดิม

| # | ไฟล์ | Hotspot | ใช้อยู่ไหม | ผลตรวจ |
|---|---|---|---|---|
| 1 | `core/utils/pipes/highlight-obj-pipe.ts` บรรทัด 36 | XSS: `bypassSecurityTrustHtml` | ❌ ไม่มีที่ไหนใช้ | ลบไฟล์ได้ |
| 2 | `core/utils/pipes/highlight-obj-pipe.ts` บรรทัด 30 | DoS: regex `/<[^>]*>?/gm` | ❌ | ลบไฟล์ได้ |
| 3 | `core/utils/pipes/parse-highlight-pipe.pipe.ts` บรรทัด 40 | DoS: regex `/<[^>]*>?/gm` | ❌ ไม่มีที่ไหนใช้ | ลบไฟล์ได้ |
| 4 | `core/utils/pipes/highlight-pipe.pipe.ts` บรรทัด 26 | XSS: `bypassSecurityTrustHtml` | ✅ embled ผลค้นหาไฟล์ (`item.description \| highlight`) | ⚠ ไม่ Safe |
| 5 | `core/utils/pipes/highlight-text-dynamic-pipe.pipe.ts` บรรทัด 47 | XSS | ✅ การ์ด/รายการผลค้นหา | ⚠ ไม่ Safe |
| 6 | `core/utils/pipes/highlight-text-dynamic-pipe.pipe.ts` บรรทัด 73 | XSS | ✅ | ⚠ ไม่ Safe |

## ข้อเท็จจริง

- **`highlightObj` และ `parseHighlight` ไม่มีที่ไหนใช้:** ไม่มีใน template, ไม่มี import และไม่มี spec → ลบทั้ง 2 ไฟล์ได้ หน้าเว็บไม่เปลี่ยน hotspot หายไป 3 ตัว (#1–3)
  - ถ้าอยากเก็บไฟล์ไว้ ก็แก้ regex เป็น `/<[^<>]*>?/g` แทนได้ ซึ่งผลเหมือนเดิมเมื่อแทนด้วย `''` และเป็นแบบ linear
- **`highlight` และ `highlightTextDynamic` แสดงเนื้อหาจาก Elasticsearch เป็น HTML โดยไม่ผ่าน sanitizer**
  - เนื้อหามาจาก RSS (`sao_search_rss` ซึ่งเป็นแหล่งภายนอก), OCR และไฟล์ที่ผู้ใช้อัปโหลด
  - ถ้าในเอกสารมี `<img onerror=…>` หรือ `<script>` ก็จะรันในหน้าเว็บของผู้ใช้ได้ → **กด Safe ไม่ได้**
- **ทีมเคยแก้ไปแล้วรอบหนึ่ง แต่ revert ออก**
  - แก้ใน `518061d` (2026-11-22): ส่ง string ธรรมดาให้ Angular sanitize, เปลี่ยนไฮไลต์เป็น class `sao-highlight`, ย้ายสีเหลืองไปไว้ใน `styles.scss`, เอกสาร HTML เหลือแค่ `<body>`
  - revert ใน `c35f398` พร้อมเหตุผล: *"It changes how indexed HTML documents look (inline styles are stripped); on hold until the team lead decides."*
  - ทั้งสอง commit อยู่ใน main แล้ว (merge มาจาก trial ใน `710425e`) จึงหยิบกลับมาใช้ได้

## ทางเลือกสำหรับ #4–6

| ทาง | ทำอะไร | ข้อดี | ข้อเสีย |
|---|---|---|---|
| **ก. เอา `518061d` กลับมา** | ให้ Angular sanitize ทั้งหมด | ปิด XSS ได้จริง hotspot หาย และโค้ดกับ spec มีพร้อมแล้ว | เอกสาร HTML เสีย inline style (เหตุผลเดิมที่ revert) ต้องให้หัวหน้าทีมอนุมัติ |
| **ข. DOMPurify** | กรอง HTML ด้วย DOMPurify (ตัด script และ `on*` แต่เก็บ `style` ไว้) ก่อนส่งเข้า `bypassSecurityTrustHtml` | ปิด XSS และหน้าตาเอกสาร HTML ใกล้เดิม | ต้องเพิ่ม dependency ใหม่ และ hotspot ยังขึ้น แต่กด Safe ได้พร้อมเหตุผลว่ากรองแล้ว |
| **ค. Acknowledged** | ไม่แก้ กด Acknowledged ใน Sonar ว่ารู้ความเสี่ยงแล้ว รอหัวหน้าทีม | ไม่เปลี่ยนอะไร | ความเสี่ยง XSS ยังอยู่จริง |
