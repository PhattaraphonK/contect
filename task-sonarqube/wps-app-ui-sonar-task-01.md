# wps-app-ui — Sonar issues รอบ 1 (3,378 ตัว)

- **Repo:** `C:\Users\DaySz\Desktop\SAO\wps-app-ui` (WordPress / PHP บน Docker + k8s) · branch **`main`** (scan-only) · อ้างอิง `fd8748a1`
- **⚠ ห้าม commit / push ที่ `prod`** เพราะ push แล้ว deploy ขึ้น production ทันที
- **ที่มา:** `C:\Users\DaySz\Desktop\Betime\context\sonaqube\isure1.md` (2026-12-02) · **สถานะ: ✅ ก. commit แล้ว `8d1c115e` · ✅ ข. ใช้ทาง 1 ผ่าน `sonar-project.properties` (`af1b5370`) → 3,378 เหลือ 9 · รอบ 2 (9 ตัว) แก้แล้ว ยังไม่ commit**
  - **รอบ 2 (scan หลัง `af1b5370`): 9 ตัว**
    - `payload.css` "duplicate transform" ×4 (keyframes `100%`): ลบ `transform: translateY(0);` ซึ่งโดน `transform: scale(…)` ที่อยู่ถัดไปใน block เดียวกันทับอยู่แล้ว → ค่าที่มีผลจริงของทุก block เหมือนเดิม (ตรวจด้วยสคริปต์)
    - `sao-custom.php` "useless assignment `$noti`": ลบโค้ดที่ไม่ได้ใช้ใน `sao_custom_menu_card` (`$responseBody_task` / `$noti`) แล้วส่ง `$img` ให้ `sprintf` ตรง ๆ
      - harness PHP 8,000 ชุดเทียบกับ HEAD: HTML และการเรียก API เหมือนเดิม 100% · ที่หายไปมีแค่ warning *"Trying to access array offset on int"* 2,866 ตัว ที่โค้ดตายนี้เคยเขียนลง error log ทุกครั้งที่สร้างการ์ด
      - ตอนเทียบต้องแปลง line ending ให้ตรงกัน เพราะ string ที่ขึ้นหลายบรรทัดจะมี `\r` ติดมาถ้าไฟล์เป็น CRLF
    - `sweetalert.css` ×3 (contrast ×2, duplicate selector): เป็น library ของคนอื่น · `sonar.exclusions` ในไฟล์ใช้ไม่ได้ (น่าจะโดน pipeline ทับ) → เปลี่ยน `sonar.inclusions` ให้ระบุไฟล์ของ sao-custom เอง (`**/*.php`, `js/**`, `css/style.css`, `css/payload.css`) · จำลองแล้วแม้ไม่มี exclusions ก็เหลือแค่ 9 ไฟล์ของเรา
    - `script.js` "Prefer top-level await" (`fetchSystems();`): **แก้ไม่ได้ → กด Accept**
      - ไฟล์โหลดด้วย `wp_enqueue_script` ซึ่งเป็น classic script ไม่ใช่ ES module → `await` ที่ top level เป็น syntax error
      - ถ้าเปลี่ยนเป็น module ฟังก์ชันอย่าง `saveinput` จะไม่เป็น global แล้วปุ่ม `onclick` ในตารางสิทธิ์จะพัง
      > script.js is loaded by wp_enqueue_script as a classic script, not an ES module, so top-level await is a syntax error there; making it a module would hide the global functions the inline onclick handlers call.
  - **ฟังก์ชันที่ Sonar ชี้:** `generate_menu_url_func` (43), `getTaskCount` (16) ใน `sao-custom.php` และ callback `.then((data) => …)` ใน `getdatatable()` ของ `js/script.js` (38)
    - PHP หาด้วยสคริปต์ประมาณค่าที่ทำตามกฎของ Sonar ได้ 43 และ 16 ตรงกับ Sonar · JS ใช้ eslint-plugin-sonarjs
  - **PHP:** แยกเป็น `sao_custom_response_value()` (ใช้ร่วมกันทั้งสองฟังก์ชัน), `sao_custom_menu_cards()`, `sao_custom_menu_card()` และ `sao_custom_task_counts()`
    - ส่วนสร้างการ์ดก๊อปมาทั้งก้อน รวมโค้ด `$responseBody_task` ที่ไม่ได้ใช้และคอมเมนต์เดิม เพื่อให้ warning ของ PHP ออกมาเหมือนเดิมด้วย
  - **JS:** แยกเป็น `systemRoleStepText`, `systemRoleButtons`, `systemRoleUserCells`, `systemRoleRowAllSteps`, `systemRoleRowStep2` และ `systemRoleRowStep1`
    - ⚠ **บั๊กเดิมที่คงไว้:** ใน `data_type == "2"` สถานะขั้น 2 แบบ "ไม่อนุมัติให้ใช้งาน" เช็กจาก `approved_status_step3` แทน step2 (เขียนคอมเมนต์บอกไว้แล้ว) ถ้าจะแก้ควรแยกเป็นงานต่างหาก
  - **ผลทดสอบ**
    - PHP golden ใน `php:8.3-cli`: ผลจากไฟล์เดิมกับไฟล์ใหม่เหมือนกันทุกไบต์ ทั้ง 4,000 ชุด × 2 ฟังก์ชัน
      - เทียบ HTML, ค่าที่คืน, การเรียก `wp_remote_get` / `post` (URL + headers) และ warning ของ PHP
      - ครอบคลุม: GET 1,474 · POST 489 · มีการ์ด 380 · exception 73 · มีค่า task count 73 · ไม่ได้ login 749
      - ลองแก้โค้ดให้ผิด → เห็นผลต่าง 666 ชุด
    - `php -l` ผ่าน · ทุกฟังก์ชันในไฟล์ได้ไม่เกิน 13
    - JS golden (node): 20,000 ชุด ตรงทุกชุด (มีแถวในตาราง 7,819 ชุด · throw เหมือนกัน 729 ชุด) · ลองแก้บั๊ก step2/step3 → ต่าง 1,083 ชุด · sonarjs ไม่เหลือฟังก์ชันที่เกิน 15
    - spec เก็บไว้ที่ `C:\Users\DaySz\Desktop\SAO\sao-tsea-local\golden-tests\wps-app-ui\` (มี README วิธีรัน)
- รายการครบทุกตัว (component, ประเภท, ไฟล์) อยู่ใน `wps-app-ui-sonar-issues-01.csv` ในโฟลเดอร์เดียวกัน

## สรุป

| กลุ่ม | จำนวน | หมายเหตุ |
|---|---|---|
| **โค้ดของทีม** (`plugins/sao-custom`) | **3** | ฟังก์ชันซับซ้อนเกินทั้ง 3 ตัว |
| **plugin และธีมของคนอื่น** | **3,375** | 23 plugin + ธีม neve / twentytwenty* · ไม่มีตัวไหนอยู่ใน WordPress core |

แยกตามประเภท:

| ประเภท | จำนวน |
|---|---|
| Cognitive Complexity (ฟังก์ชันซับซ้อนเกิน) | 1,337 — ตัวที่หนักที่สุดได้ **3,778** มี 298 ตัวที่เกิน 50 |
| ข้อความซ้ำ ควรแยกเป็น constant | 1,326 |
| ฟังก์ชันซ้อนเกิน 4 ชั้น | 272 |
| `id` ซ้ำใน HTML | 148 |
| ชื่อ constant ไม่ตรงรูปแบบ | 111 |
| ฟังก์ชันว่าง | 66 |
| CSS shorthand | 33 |
| อื่น ๆ (เช่น `default` ใน `switch` ไม่อยู่ท้าย, `if` ไม่มีปีกกา, `preg_replace` → `str_replace`, `var`) | 85 |

ตาม plugin (5 อันดับแรก): echo-knowledge-base 653 · ultimate-member 550 · wp-security-audit-log 352 · login-customizer 300 · wp-all-import 255

## ปัญหาของการแก้โค้ด plugin ของคนอื่น

1. **ถูกเขียนทับตอนอัปเดต plugin:** อัปเดตผ่าน wp-admin หรือเปลี่ยนเวอร์ชันเมื่อไหร่ ที่แก้ไว้หายหมด และ issue จะกลับมา
2. **เกือบทั้งหมดเป็นการ refactor โครงสร้าง** (ซับซ้อน / ข้อความซ้ำ / ซ้อนลึก 2,935 ตัว) ไม่ใช่บั๊ก
   - ต้องเข้าใจ logic ของ plugin ทั้งตัว
   - ไม่มีเทสต์ของ plugin ให้ใช้เช็ก
   - บนเครื่องไม่มี PHP ต้องรันผ่าน Docker
   - ฟังก์ชันที่ซับซ้อนระดับ 3,778 แยกให้ปลอดภัยแทบไม่ได้
3. **การเปลี่ยนชื่อ constant (111 ตัว)** จะทำให้ plugin พังทันที ถ้าโค้ดที่อื่นหรือ plugin อื่นอ้างชื่อเดิมอยู่
4. ทีมเคยแก้ plugin ไปแล้ว 1,030 ไฟล์ใน main (ThanasinP วันที่ 1 ธ.ค.) จึงยิ่งเสี่ยงเรื่องการ merge กับการอัปเดต plugin

## แนวทางที่เสนอ

### ก. โค้ดของทีม (`sao-custom`) — แก้ (3 ตัว)

| ไฟล์ | Sonar | วิธีแก้ |
|---|---|---|
| `sao-custom/sao-custom.php` (ฟังก์ชันที่ได้ 43) | 43 | แยกเป็นฟังก์ชันย่อย |
| `sao-custom/sao-custom.php` (ฟังก์ชันที่ได้ 16) | 16 | แยกเป็นฟังก์ชันย่อย |
| `sao-custom/js/script.js` (ฟังก์ชันที่ได้ 38) | 38 | แยกเป็นฟังก์ชันย่อย |

- ต้องหาให้ได้ก่อนว่าเป็นฟังก์ชันไหน: JS ใช้ eslint-plugin-sonarjs ที่มีอยู่แล้ว ส่วน PHP ต้องดูโค้ดเอง (หรือรันเครื่องมือใน Docker)
- ทดสอบด้วย golden test ที่เทียบโค้ดเดิมกับโค้ดใหม่ แบบเดียวกับ repo อื่น
  - PHP: รันผ่าน container `php:8.3-cli`
  - JS: รันผ่าน node

### ข. plugin และธีมของคนอื่น — **ไม่แก้โค้ด** (3,375 ตัว) เลือก 1 ทาง

1. **(แนะนำ) ตั้งให้ Sonar ไม่ scan โค้ดของคนอื่น**
   - ตั้ง `sonar.exclusions` ให้ข้าม `app/wp-admin/**`, `app/wp-includes/**`, `app/wp-content/themes/**` และ plugin ทุกตัวยกเว้น `sao-custom`
   - หรือตั้ง `sonar.inclusions=app/wp-content/plugins/sao-custom/**` ให้ scan แค่โค้ดของทีม
   - ตั้งได้ในหน้า Sonar (Project Settings → Analysis Scope) หรือใน pipeline (repo CICD) ต้องให้หัวหน้าทีมหรือ DevOps อนุมัติ
   - ข้อดี: issue ของคนอื่นหายไปทั้งหมด ตัวเลขใน Sonar จะสะท้อนคุณภาพโค้ดของทีมจริง และอัปเดต plugin ได้ตามปกติ
2. **กด Accept ทีละกลุ่มใน Sonar:** ใช้ Bulk Change ใน Sonar กรองตามไฟล์หรือ rule แล้วกด Accept ทีเดียว พร้อมเหตุผลว่า *"third-party plugin/theme code, not maintained by the team; changes would be overwritten by plugin updates"*
3. **แก้เฉพาะตัวที่ปลอดภัยและเล็ก** แบบที่ทีมเคยทำ เช่น ฟังก์ชันว่าง 66 ตัวที่แค่เติมคอมเมนต์ หรือ `if` ที่ไม่มีปีกกา แต่ไม่แตะ refactor ใหญ่และการเปลี่ยนชื่อ constant ส่วนที่เหลือยังต้องใช้ทาง 1 หรือ 2 อยู่ดี

## ที่ต้องตัดสินใจ
1. ให้เริ่มแก้กลุ่ม ก. (`sao-custom` 3 ตัว) เลยไหม
2. กลุ่ม ข. จะใช้ทาง 1, 2 หรือ 3 (ทาง 1 ต้องให้หัวหน้าทีมหรือ DevOps เปิดให้)
