# sao-tsea-web-search-engine — Sonar code smells รอบ 3 (163 ตัว)

- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-tsea-web-search-engine` (Angular 16) · branch `main` · อ้างอิง `710425e`
- **ที่มา:** รายการที่เจ้าของส่งมา (2026-11-27) · **สถานะ (2026-11-30): ✅ แก้ไป 139 ตัว (ทุกกลุ่มยกเว้น C) · commit แล้ว `dc48183` (เจ้าของ commit เอง) · ✅ C (scss ว่าง 24 ตัว) แก้แล้ว 2026-11-30 ยังไม่ commit · ✅ บล็อก alfresco แก้แล้ว (ลบคอมเมนต์ + `if` ว่าง ตามที่เจ้าของเลือก) ยังไม่ commit**
  - alfresco: พารามิเตอร์ 3 ตัวยังอยู่ ผู้เรียก 2 จุดจึงไม่ต้องแก้ · import `AlfrescoResponseModel` ไม่ได้ใช้แล้ว (เดิมก็ใช้แค่ในคอมเมนต์) แต่ไม่ได้แตะเพราะ Sonar ไม่ได้แจ้ง · ยิง HTTP เหมือนเดิม (`alfRequest$` เป็น `of(null)` เสมอ ทั้งก่อนและหลังแก้)
  - **C:** ลบไฟล์ scss 24 ไฟล์ และลบบรรทัด `styleUrls` ใน 24 component
    - build เทียบก่อน/หลัง: CSS เหมือนเดิมทุกไบต์ · JS ต่างเฉพาะ `encapsulation:2` ที่เพิ่มใน component ที่ไม่มี style (20 ตัวที่อยู่ใน bundle) ส่วน `runtime` ต่างแค่ชื่อตัวแปรที่ถูกย่อและ hash ของ chunk
    - ไม่มีไฟล์ไหนใน `src` ที่อ้าง `_ngcontent` / `_nghost`
    - `tsc` / `ng build` ผ่าน · `ng test` ผ่าน 49/51 เท่าเดิม
  - **alfresco** (`search-engine.service.ts`): Sonar ชี้ตัวนี้จริง ถ้าลบคอมเมนต์จะเหลือ `if (!isFilterSearch) {}` ว่าง และพารามิเตอร์ `alfPage`, `alfSize`, `isFilterSearch` จะไม่ถูกใช้ (ตอนนี้ก็ใช้แค่ในคอมเมนต์อยู่แล้ว)
  - จำนวนจริงเมื่อนับใหม่: A = 85, B = 34, C = 24, D = 7 (ไม่ใช่ 8), E = 4, F = 2, G = 2, H = 2, I = 2, J = 1 → รวม 163
  - B: ใน `search-engine.service.ts` ลบ `/* condition */` กับ `// fixedDicts` แต่**คงบล็อก alfresco ไว้** เพราะถ้าลบจะเหลือ `if (!isFilterSearch) {}` ว่าง ซึ่งจะกลายเป็น issue ใหม่
  - **ผลทดสอบ**
    - `tsc` และ `ng build` ผ่าน
    - compile ไฟล์ของเดิมเทียบกับของใหม่ (ตัดคอมเมนต์): 28 ไฟล์ได้ JS / HTML **เหมือนเดิมทุกตัวอักษร** (กลุ่ม readonly และคอมเมนต์ทั้งหมด) อีก 12 ไฟล์ต่างเฉพาะจุดที่ตั้งใจแก้ (D, E, F, G, H, I, J)
    - golden highlight 30,024 ชุด ตรงทุกชุด · regex escape สุ่มเทียบ 200,000 ชุด ตรงทุกชุด
    - `ng test` ผ่าน 49/51 เท่าเดิม
- **ห้าม commit** `src/environments/environment.ts`

## สรุปตามกลุ่ม

| กลุ่ม | ประมาณ | ความเสี่ยง | สรุปวิธีแก้ |
|---|---|---|---|
| A. `readonly` (member ที่ไม่ถูกกำหนดค่าใหม่) | ~95 | ไม่มี | เติม `readonly` |
| B. คอมเมนต์ที่เป็นโค้ดเก่า | ~40 | ไม่มี | ลบคอมเมนต์ |
| C. ไฟล์ scss ว่าง | 24 | ต่ำมาก | ลบไฟล์ และลบ `styleUrls` |
| D. label ไม่ผูกกับ input | 8 | ไม่มี | ใส่ `for`/`id` หรือเปลี่ยนเป็น `span` |
| E. optional chain | 4 | ไม่มี | `a && a.b` → `a?.b` |
| F. escape ที่ไม่จำเป็น `\"` | 2 | ไม่มี | ลบ `\` |
| G. `if` เป็นคำสั่งเดียวใน `else` | 2 | ไม่มี | `else { if` → `else if` |
| H. ternary ซ้อน | 2 | ไม่มี | แยกออกเป็นเมธอด |
| I. `scope` บน `<td>` | 2 | ไม่มี | ลบ attribute |
| J. `alt="image"` | 1 | ไม่มี | เปลี่ยนข้อความ alt |

## A. `readonly` (~95 ตัว)

- ใช้กับ service และ field ที่ inject ผ่าน constructor เช่น `private _httpClient: HttpClient` → `private readonly _httpClient: HttpClient` และกับ `Subject` / `BehaviorSubject` ที่ไม่เคยถูกกำหนดค่าใหม่
- ไฟล์ที่เกี่ยว:
  - **service:** `ds.service`, `search-engine.service`, `search-input.panel.service`, `form-search-template.service`, `word-directionary.service`, `user-activity-service`, `menu.service`, `form-service`, `page-loading.service`
  - **component:** `card-or-list-view`, `search-input-panel`, `word-dictionary`, `user-activity`, embled `search-engine.component`, `navbar-menu`, `navbar-mobile-submenu`, `navbar`, `profile-menu`, `layout`, `form-detail`, `form`, `page-loading`
  - **อื่น ๆ:** pipe 3 ตัว (`domSanitizer`) และ `click-outside.directive`
- **ผลต่อการทำงาน:** ไม่มี `readonly` มีผลแค่ตอน compile ถ้ามีที่ไหนกำหนดค่าใหม่ รวมถึงใน template (โปรเจกต์เปิด `strictTemplates`) build จะ error ให้เห็นทันที

## B. คอมเมนต์ที่เป็นโค้ดเก่า (~40 ตัว)

| ไฟล์ | ที่จะลบ |
|---|---|
| `app.component.html` | `<!-- <app-responsive-helper> -->` |
| `word-dictionary.component.html` | 3 บล็อก (`th` / `td` / `ng-template #noData`) |
| `user-activity.component.html` | บล็อก mock data (รวมคอมเมนต์ `<!-- Mock-->` ที่อยู่ด้านบน) |
| `user-activity.component.ts` | **โค้ดเวอร์ชันเก่าที่คอมเมนต์ไว้ทั้งก้อน** (บรรทัด 1–242 ส่วนใหญ่เป็นคอมเมนต์ จากทั้งไฟล์ 333 บรรทัด) |
| `auth.component.html`, `sign-in.component.html` (remember me), embled `search-engine.component.html` (`mat-paginator`), `navbar-menu.component.html`, `navbar.component.html`, `layout.component.html` (`app-footer`) | ไฟล์ละ 1 บล็อก |
| `sidebar.component.html` | 5 บล็อก (ปุ่ม toggle, Dark Theme, Sign out, รูป, svg) รวมคอมเมนต์หัวข้อที่อยู่ด้านบนของบล็อกที่ลบ |
| `search-input-panel.component.ts`, `search-engine.service.ts` | โค้ดที่ถูกคอมเมนต์ไว้ เช่น `/* condition: … */`, `// public fixedDicts` |

- คอมเมนต์ที่เป็นคำอธิบาย เช่น `<!-- Logo -->` หรือ `<!-- Desktop Menu -->` **คงไว้**
- ⚠ **ต้องตัดสินใจ:** Sonar นับใน `search-input-panel.ts` 1 ตัว และ `search-engine.service.ts` 1 ตัว แต่ในไฟล์มีโค้ดที่ถูกคอมเมนต์อยู่ 2–3 จุด โดย Sonar ไม่บอกเลขบรรทัด **ผมจะลบทุกจุดที่เป็นโค้ดในไฟล์ที่ Sonar ชี้** ถ้าอยากให้ลบเฉพาะจุดที่ Sonar ชี้ ให้ส่งเลขบรรทัดมา
- **ผลต่อการทำงาน:** ไม่มี เพราะเป็นคอมเมนต์

## C. ไฟล์ scss ว่าง (24 ไฟล์)

- ไฟล์ว่างจริง (มีแต่ช่องว่าง) และแต่ละไฟล์มีแค่ component ของตัวเองที่อ้างผ่าน `styleUrls`
- **วิธีแก้:** ลบไฟล์ `.scss` และลบบรรทัด `styleUrls` ใน component นั้น
- **ผลต่อการทำงาน:** หน้าตาเหมือนเดิม
  - หลังลบ Angular จะไม่ใส่ attribute `_ngcontent-xxx` ให้ element ใน component นั้น เพราะไม่มี style ให้ scope
  - attribute นี้ใช้แค่กับ style ของ component ตัวเอง ซึ่งว่างอยู่แล้ว style ของ component อื่นและ style global ไม่ได้ใช้ attribute นี้
- รายชื่อ: alert / confirmation / custom-display / dialog / search-template dialog, apps `search-engine` result, auth ×4 (forgot-password, new-password, sign-up, two-steps), bottom-navbar, footer, navbar-menu, navbar-mobile-menu, navbar-mobile-submenu, navbar-mobile, navbar-submenu, profile-menu, sidebar-menu, sidebar-submenu, sidebar, layout, page-loading, responsive-helper

## D. label ไม่ผูกกับ input (8 ตัว)

| ไฟล์ | วิธีแก้ |
|---|---|
| `form-detail.component.html` ×3 (ชื่อฟิลด์ / ประเภท / คำอธิบาย) | ใส่ `for="form-name"` และ `id="form-name"` ที่ input (ในทำนองเดียวกันกับ `form-type` และ `form-description`) → คลิกที่ชื่อแล้ว cursor จะไปที่ช่องกรอก |
| `footer.component.html` ×3 | เป็นข้อความเฉย ๆ ไม่มีช่องกรอก จึงเปลี่ยน `<label>` เป็น `<span>` (class เดิม) |
| `sign-in.component.html` ×1 ("ความช่วยเหลือ" ในลิงก์) | เปลี่ยนเป็น `<span>` (class เดิม) |

- ตรวจแล้วว่าไม่มี CSS ไหนเลือก `label` โดยตรง และ `label` กับ `span` เป็น inline เหมือนกัน หน้าตาจึงไม่เปลี่ยน
- Sonar นับ 8 ตัว แต่ที่เจอมี 7 ตัว ตัวที่ 8 น่าจะอยู่ในบล็อก remember-me ที่ถูกคอมเมนต์ไว้ใน sign-in ซึ่งจะหายไปเองเมื่อลบคอมเมนต์ในกลุ่ม B

## E. optional chain (4 ตัว)

| ไฟล์ | เดิม | ใหม่ |
|---|---|---|
| `highlight-text-dynamic-pipe.pipe.ts` บรรทัด 64 | `highlight && highlight[source.key]` | `highlight?.[source.key]` |
| `parse-highlight-pipe.pipe.ts` บรรทัด 11 | `!sourceData \|\| !sourceData.highlight` | `!sourceData?.highlight` |
| embled `search-engine.component.ts` บรรทัด 201 | `value && value.id` | `value?.id` |
| embled `search-engine.component.ts` บรรทัด 204 | `this.initSearchForm?.advance && this.initSearchForm.advance.length === 1` | `this.initSearchForm?.advance?.length === 1` |

- ทุกจุดอยู่ในเงื่อนไข `if` ซึ่งดูแค่จริงหรือเท็จ ผลจึงเหมือนเดิมทุกกรณี
- embled บรรทัด 204 กับ 201 เป็นตัวที่น่าจะถูกชี้ ส่วนบรรทัด 398 และ 489 (`index && index.length > 0`) **ไม่แตะ** เพราะถ้าเขียนเป็น optional chain ต้องเปลี่ยนรูปการเปรียบเทียบ
- highlight pipe: ไฟล์นี้เพิ่งทดสอบเทียบ 30,024 ชุดไป จะรันชุดเดิมอีกรอบหลังแก้

## F. escape ที่ไม่จำเป็น (2 ตัว)

- `highlight-obj-pipe.ts` บรรทัด 36 และ `highlight-pipe.pipe.ts` บรรทัด 26: `/\\\"/g` → `/\\"/g`
- **ผลต่อการทำงาน:** ไม่มี เพราะ `\"` ใน regex คือ `"` อยู่แล้ว เป็น regex ตัวเดียวกัน

## G. `if` เป็นคำสั่งเดียวใน `else` (2 ตัว)

- `search-input-panel.component.ts` บรรทัด 271 (`onMatchTypeChange`) และ `word-dictionary.component.ts` บรรทัด 131
- เปลี่ยน `} else { if (…) {…} }` เป็น `} else if (…) {…}` คอมเมนต์ที่อยู่ข้างในย้ายไปไว้ข้างบน
- **ผลต่อการทำงาน:** ไม่มี

## H. ternary ซ้อน (2 ตัว)

- embled `search-engine.component.ts` บรรทัด 380 และ 481 ใช้นิพจน์เดียวกัน:
  ```ts
  !this.isFilterSearch ? (this.currentSearchForm.index == 'ทั้งหมด' || !findIndexName ? this.fullTextIndex : findIndexName.id) : this.filterIndex
  ```
- **วิธีแก้:** แยกเป็นเมธอด `private resolveSearchIndex(findIndexName)` ที่ใช้ `if` ธรรมดา แล้วให้ทั้ง 2 ที่เรียกเมธอดนี้ ลำดับการเช็กเหมือนเดิม และยังใช้ `==` เหมือนเดิม
- **ผลต่อการทำงาน:** ไม่มี

## I. `scope` บน `<td>` (2 ตัว)

- `word-dictionary.component.html` บรรทัด 56 และ 59: `<td scope="col" …>` ลบ `scope` ออก
- `scope` ใช้ได้กับ `<th>` เท่านั้น บน `<td>` browser จะไม่สนใจอยู่แล้ว ส่วน `<th scope>` ตัวอื่นคงไว้
- **ผลต่อการทำงาน:** ไม่มี

## J. alt ซ้ำคำว่า image (1 ตัว)

- `card-or-list-view.component.html` บรรทัด 28: `alt="image"` → `alt="ภาพประกอบผลการค้นหา"`
- **ผลต่อการทำงาน:** เปลี่ยนแค่ข้อความ alt ที่เห็นตอนรูปโหลดไม่ขึ้นหรือที่ screen reader อ่าน

## วิธีทดสอบ

1. `tsc` และ `ng build` ต้องผ่าน (`strictTemplates` จะจับได้ถ้า `readonly` ชนกับ template หรือ `styleUrls` อ้างไฟล์ที่ลบไปแล้ว)
2. `ng test` ต้องผ่าน 49/51 เท่าเดิม (2 ตัวที่ fail อยู่แล้วคือ `CardOrListViewComponent` ไม่มี `HttpClient`)
3. golden highlight (30,024 ชุด) ต้องตรงทุกชุดหลังแก้กลุ่ม E และ F
   - pipe อีก 2 ตัว (`highlight-obj-pipe`, `highlight-pipe`) ทำ spec ชั่วคราวเทียบ regex เดิมกับใหม่ด้วย
4. เช็กว่าไม่มีไฟล์ไหนยังอ้างถึงไฟล์ scss ที่ลบไป
5. ลองบนหน้าเว็บ: navbar, sidebar, footer, ค้นหา + ผลลัพธ์ + ไฮไลต์, dialog, word dictionary, user activity, จัดการ form (กดที่ชื่อฟิลด์แล้ว cursor ต้องไปที่ช่องกรอก)

## ถ้าต้องย้อน
แก้ทั้งหมดใน commit เดียว ย้อนได้ด้วย `git revert <commit>`
