# sao-tsea-web-mdm — Sonar Major (99 ตัว)

- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-tsea-web-mdm` · branch `master` · อ้างอิง `705ba35`
- **ที่มา:** รายการ Major ที่เจ้าของส่งมา (2026-11-30) · **สถานะ: ✅ A commit แล้ว `d1d01e0` (เจ้าของ commit เอง) · ✅ B commit แล้ว `0d8bc14` · C: C2 แก้แล้ว ยังไม่ commit · C1 รอกด Won't fix ใน Sonar · C3 เจ้าของเลือกไม่เปลี่ยนสี → รอกด Accept ใน Sonar**
  - **C3 ข้อความสำหรับกด Accept:**
    > Colours follow the current approved design for this internal system. The contrast is slightly under 4.5:1 (3.2–4.3:1), on short UI elements: a selected calendar day, the search clear button and a dialog status icon. Accepted; to be revisited with the design team.
    - ปุ่ม × และไอคอนใน dialog เป็นไอคอน ซึ่งใช้เกณฑ์ 3:1 (ผ่านแล้ว) ส่วนวันที่ในปฏิทินเป็นตัวเลขจริง จึงต่ำกว่าเกณฑ์ข้อความ
  - **C2:** `<div class="table-scroll" … role="region">` → `<section class="table-scroll" tabindex="0" aria-label="…">` (ปิดด้วย `</section>`)
    - CSS เลือกด้วย `.table-scroll` อย่างเดียว ไม่มี selector ที่เลือกจากชื่อ tag `section` หรือ `div` ทั้งใน component และ global
    - `tsc` / `ng build` ผ่าน · spec ของ list-user-inspected ผ่าน 27/27
    - ตัว `tabIndex` ยังต้องกด Accept ใน Sonar:
      > Scrollable table region: tabindex="0" lets keyboard users focus and scroll it (WCAG 2.1.1). It is a labelled section, not a control.
  - **C3:** หาเจอคู่ที่ไม่ผ่านไฟล์ละ 1 คู่ (ตรงกับ 3 ตัวที่ Sonar นับ) · สีที่เสนอคือสีที่ใกล้ของเดิมที่สุดที่ผ่านเกณฑ์ (hue และ saturation เดิม ลดแค่ความสว่าง)

    | ไฟล์ · selector | สีที่ใช้ | ตอนนี้ | เสนอ | ratio |
    |---|---|---|---|---|
    | `input-date` · `.mat-calendar-body-selected` (วันที่ที่เลือกในปฏิทิน ตัวอักษรขาว) | พื้นหลัง | `#ff5722` | `#df3500` | 3.16 → 4.52 |
    | `list-user-inspected` · `.search-clear` (ปุ่ม × ล้างช่องค้นหา) | ตัวอักษร | `#74787f` | `#6b6e75` | 3.93 → 4.53 |
    | `user-inspected-dialog` · `.dialog-icon` (ไอคอนวงกลมสีเขียวใน dialog) | ตัวอักษร/ไอคอน | `#25834a` | `#247f48` | 4.30 → 4.53 |
  - **B1 `searchApprovalList`:** เปลี่ยนเป็นรับ object `ApprovalListQuery` ค่า default เหมือนเดิม และแก้ผู้เรียกกับ spec 2 จุดตาม
    - golden: เทียบ URL, query string และค่าที่ส่งเข้า subject กับโค้ดใน HEAD 3,000 ชุด ตรงทุกชุด · ลองแก้ default ให้ผิดแล้วเทสต์ fail
  - **B2 selector ซ้ำ:**
    - รวม `.unit-submission-table` สองบล็อกเป็นบล็อกเดียว (2 ไฟล์) โดยใส่ rule ของบล็อกแรกไว้ต้นบล็อกที่สอง ลำดับระหว่างกันเหมือนเดิม
    - ลบ `.mat-card { overflow: visible !important }` ของบล็อกแรก เพราะ `overflow: hidden !important` ในบล็อกหลังชนะอยู่แล้ว (ค่า visible ไม่เคยถูกใช้)
    - `button`: ย้าย `border-radius` ขึ้นไปรวมกับ `button` ตัวแรก
    - **ตรวจ:** compile scss ของ HEAD เทียบกับของใหม่ แล้วคำนวณค่าที่ชนะของทุก (selector, property) → ต่าง 0 ทั้ง 3 ไฟล์
      - ลำดับ rule สลับกับ `.oag-card`, `.toolbar …` และ `.loading` แต่ใน template ทั้งสามเป็น element ตัวนอกหรือพี่น้องของ `app-table.unit-submission-table` ไม่มี element ไหนโดนทั้งสอง selector จึงไม่มีผล
  - **B3 แผนที่ SDK:** ใช้ทางเลือกที่แนะนำ (เจ้าของไม่ได้เลือก) แทนโค้ด 13 บรรทัดด้วยคอมเมนต์ 2 บรรทัดที่บอกว่าเอากลับได้จาก commit `705ba35`
  - `tsc` และ `ng build` ผ่าน · เทสต์ 2 รอบ ผ่าน 1052/1053 ทั้งสองรอบ เท่ากับ baseline
  - **A1 label 45 ตัว:**
    - ใส่ `for`/`id` 26 ตัว (view-user-inspected 24 · reject-reason 1 · handle-unit-inspected 1)
    - เปลี่ยนเป็น `span` 19 ตัว (list-static 14 · footer 3 · sign-in 1 · view-user-inspected 1)
    - ใน view-user-inspected บรรทัด 102 label อยู่เหนือปุ่มดาวน์โหลด ถ้าผูก `for` การคลิกข้อความจะไปกดดาวน์โหลด จึงเปลี่ยนเป็น `span` แทน
  - **A2:** ลบคอมเมนต์โค้ด 13 จุด และเขียนคอมเมนต์ 2 จุดใหม่ให้ไม่มีรูปแบบโค้ด (list-user-inspected บรรทัด 2 และ table-sao บรรทัด 28 ซึ่งเนื้อหาเดิม)
  - **A3:** แก้ครบทั้ง 10 ข้อ · เพิ่ม helper `valueOnSide`, `fixedColumnLabels`, `columnFilterApiKey`, `columnFilterApiValue`, `refDocsStatusLabel`
  - **ผลทดสอบ**
    - golden ternary: `lookupKey` 20,000 ชุด · `applyColumnFilter` + fixed labels 20,000 ชุด · status label 8 ชุด → ตรงทุกชุด
      - ลองแก้โค้ดใหม่ให้ผิดแล้วเทสต์ fail ครบทั้ง 3 ข้อ
      - spec เก็บไว้ที่ `sao-tsea-local\golden-tests\web-mdm\zz-golden-major.spec.ts` (สร้างจากโค้ดใน HEAD โดยอัตโนมัติ)
    - regex รหัสผ่าน: ไล่ครบทุกอักขระ 0–0xFFFF (65,536 ตัว) ตรงกันหมด
    - compile เทียบกับของเดิม: 10 ไฟล์เหมือนเดิมทุกตัวอักษร (กลุ่มที่ลบแค่คอมเมนต์และ readonly) · 18 ไฟล์ต่างเฉพาะจุดที่ตั้งใจแก้
    - `tsc` และ `ng build` ผ่าน · เทสต์ 2 รอบ ผ่าน 1052/1053 ทั้งสองรอบ เท่ากับ baseline
- นับรวมแล้วครบ 99 ตัว: label 45 · คอมเมนต์โค้ด 15 · `isDisabled` 10 · selector ซ้ำ 7 · ternary ซ้อน 6 · contrast 3 · readonly 2 · อื่น ๆ อย่างละ 1 ตัว 11 ตัว

## สรุปตามความเสี่ยง

| กลุ่ม | จำนวน | ผลต่อการทำงาน |
|---|---|---|
| **A. แก้ได้ ไม่กระทบ** | 71 | ไม่มี (มีแค่ label 27 ตัวที่คลิกชื่อแล้ว cursor ไปที่ช่องกรอก) |
| **B. แก้ได้ แต่ต้องตรวจละเอียด** | 9 | ไม่มี ถ้าแก้ถูก |
| **C. ต้องตัดสินใจ / แนะนำไม่แก้** | 19 | ถ้าแก้จะเห็นความต่าง หรือแก้ไม่ได้เพราะ Angular บังคับ |

---

## A. แก้ได้ ไม่กระทบ (71 ตัว)

### A1. label ไม่ผูกกับ control (45 ตัว)

| ไฟล์ | จำนวน | วิธีแก้ |
|---|---|---|
| `view-user-inspected.component.html` | 25 | label อยู่คู่กับ `<input readonly>` → ใส่ `for` และ `id` ให้ตรงกัน (ตัวอย่าง: `view-ui-unit-name`) |
| `reject-reason-dialog.component.html` | 1 | label อยู่คู่กับ `<textarea>` → ใส่ `for` / `id` |
| `handle-unit-inspected.component.html` บรรทัด 212 | 1 | label "เปิดใช้งาน/ปิดใช้งาน" อยู่คู่กับ `<select formControlName="recordStatus">` → ใส่ `for` / `id` |
| `list-static.component.html` | 14 | เป็นข้อความแสดงตัวเลขบน dashboard ไม่มีช่องกรอก → เปลี่ยนเป็น `<span>` โดยใช้ class เดิม |
| `footer.component.html` | 3 | เป็นข้อความเฉย ๆ → `<span>` |
| `sign-in.component.html` | 1 | "ความช่วยเหลือ" → `<span>` |

- ตรวจแล้วว่า CSS ที่เลือก `label` โดยตรงมีแค่ใน `list-user-inspected` กับ `user-inspected-dialog` ซึ่งไม่ใช่ไฟล์ที่จะแก้ หน้าตาจึงไม่เปลี่ยน
- ไฟล์ที่เปลี่ยนเป็น `span` ทุกตัวกำหนด `block` / `flex` ผ่าน class อยู่แล้ว

### A2. คอมเมนต์ที่เป็นโค้ดเก่า (13 จาก 15 ตัว)

| ไฟล์ | ที่จะลบ |
|---|---|
| `list-company-fee.component.ts` | `openDialogAuditorUserFeeHandle` ที่ถูกคอมเมนต์ไว้ (บรรทัด 199–211) |
| `list-expert-user.component.html` | บล็อกบรรทัด 1–19 (`mat-tab-group` เก่า) |
| `dialog-trans-form.component.ts` | `// this.loadTransForm();`, `onOptionSelected` เก่า (11 บรรทัด) และ `// console.log(payload)` / `// return;` |
| `table-trans-from.component.html` | บล็อกบรรทัด 1–20 (`app-table` เก่า) |
| `handle-unit-inspected.component.html` บรรทัด 251 | `*ngIf="isFieldDisabled(...)"` ที่ถูกคอมเมนต์ไว้ |
| `list-static.component.html` | `<span>` เก่า 4 จุด (REGIS_STATUS / CONFIRM_REGIS) |
| `super-admin-dashboard.component.html` | บล็อก `<section>` เก่า 30 บรรทัด |
| `autocomplete-unitinspected/…html` | `<mat-autocomplete>` เก่า 5 บรรทัด |
| `list-user-inspected.component.html` บรรทัด 2 | เป็นคำอธิบาย แต่มี `<use href=…>` อยู่ข้างใน Sonar เลยคิดว่าเป็นโค้ด → เขียนใหม่ไม่ให้มีเครื่องหมาย `< >` |
| `dialog-sao/table-sao.component.html` บรรทัด 28 | เป็นคำอธิบายว่าซ่อนปุ่มลบ/เพิ่มไว้และวิธีเอากลับ แต่มี `[showAdd]="true"` อยู่ข้างใน → เขียนใหม่เป็นคำพูด เนื้อหาเดิม |

- คอมเมนต์ที่เป็นคำอธิบายอื่น ๆ คงไว้

### A3. อื่น ๆ (13 ตัว)

| # | ไฟล์ | เรื่อง | วิธีแก้ |
|---|---|---|---|
| 1 | `edit-request-value.service.ts` ×2, `unit-inspected-edit-request.service.ts` ×1, `unit-inspected-edit-request.ts` ×2, `dialog-unit-ref-docs.component.ts` ×1 | ternary ซ้อน (6) | แยกเป็น `if` หรือ helper ลำดับการเช็กเหมือนเดิม |
| 2 | `dialog-sao/table-sao.component.ts` (`appIdByCode`), `checkbox-group.component.ts` (`checkboxes`) | readonly (2) | เติม `readonly` |
| 3 | `view-user-inspected.component.ts` บรรทัด 69 | optional chain | `match && match[1]` → `match?.[1]` |
| 4 | `autocomplete-auditor-status.component.ts` บรรทัด 112 | ใช้ `map` แต่ไม่ได้ใช้ค่าที่คืน | → `forEach` |
| 5 | `autocomplete-unitinspected.component.ts` บรรทัด 164 | `if` เป็นคำสั่งเดียวใน `else` | → `else if` (ย้ายคอมเมนต์ขึ้นไปข้างบน) |
| 6 | `reject-reason-dialog.component.ts` บรรทัด 35 | `close(undefined)` | → `close()` ซึ่งผลเหมือนกัน (`afterClosed` ได้ `undefined` เหมือนเดิม) |
| 7 | `input-password.component.ts` บรรทัด 173 | อักขระซ้ำใน `[…]` (13 จุด) | ช่วง `ะ-์` (U+0E30–0E4C) ครอบ `่-๋ ็ ู ุ ิ ี ื เ-แ ไ โ ใ ๅ ำ` อยู่แล้ว → เหลือ `[^a-zA-Zก-ฮะ-์\s\d]` แล้วไล่เทียบทุกอักขระ 0–0xFFFF ว่าได้ชุดเดียวกัน |
| 8 | `held-box-changes.service.ts` บรรทัด 146 | reject ด้วยค่าที่อาจไม่ใช่ Error | `reject(reader.error ?? new Error('อ่านไฟล์ไม่สำเร็จ'))` เพราะ `reader.error` เป็น `DOMException \| null` ถ้าไม่ null ก็ได้ object เดิม |
| 9 | `list-search-docs.component.html` | `frameborder="0"` เลิกใช้แล้ว | ลบ attribute แล้วเพิ่ม `border: 0;` ใน `style` เดิม (`frameborder=0` คือไม่มีขอบ) |
| 10 | `super-admin-dashboard.component.scss` | ไฟล์ scss ว่าง | ลบไฟล์และ `styleUrls` (แบบเดียวกับ web-search-engine) |

---

## B. แก้ได้ แต่ต้องตรวจละเอียด (9 ตัว)

### B1. `searchApprovalList` รับพารามิเตอร์ 9 ตัว (เกิน 7) — 1 ตัว

- `manage-user-inspected.service.ts` บรรทัด 75 · ผู้เรียกมี 1 ที่ (`list-user-inspected.component.ts` บรรทัด 123) และ **spec อ้างถึง 11 จุด**
- **วิธีแก้:** เปลี่ยนเป็นรับ object เดียว `searchApprovalList({ q, page, limit, sort, order, unitName, status, coordinatorName, organizeId })` โดยค่า default เหมือนเดิมทุกตัว แก้ผู้เรียกและ spec ตาม
- **ทดสอบ:** URL และ query string ที่ยิงออกไปต้องเหมือนเดิมทุกตัวอักษร (spec ใช้ `HttpTestingController` จับอยู่แล้ว)

### B2. selector ซ้ำใน scss — 7 ตัว

| ไฟล์ | ซ้ำ |
|---|---|
| `list-same-unit-inspected.component.scss` | `.unit-submission-table` / `::ng-deep` / `.mat-card, mat-card` (บล็อกที่บรรทัด 29 กับ 111) |
| `list-unit-inspected-submission.component.scss` | เหมือนไฟล์บน (สองไฟล์นี้ก๊อปมาจากกัน) |
| `list-user-inspected.component.scss` | `button { … }` บรรทัด 30 และ 35 |

- **ความเสี่ยง:** ถ้ารวมบล็อกแล้วลำดับ rule เปลี่ยน CSS อาจทับกันต่างจากเดิม
- **วิธีแก้:** รวมบล็อกที่ซ้ำเข้าด้วยกัน
  - `button`: ย้าย `border-radius` ขึ้นไปบรรทัด 30 ได้ เพราะ rule ที่คั่นอยู่ (`:disabled`, `:focus-visible`) ไม่ได้ตั้ง `border-radius`
- **ทดสอบ:** compile scss เดิมเทียบกับของใหม่ แล้วเช็กว่า property ที่ถูกย้ายไม่มี rule ที่คั่นอยู่ตรงกลางไปตั้งค่าซ้ำ ถ้าเจอกรณีที่ลำดับมีผล จะหยุดแล้วถามก่อน

### B3. คอมเมนต์ที่ทีมตั้งใจเก็บไว้ (1 ตัวที่น่าจะถูกชี้) ⚠ ต้องเลือก

- `handle-unit-inspected.component.html` บรรทัด 413: `<app-google-map>` แบบ SDK 13 บรรทัด มีหมายเหตุว่า *"Swap back in for the embed above once a working key is in index.html"* คือเก็บไว้รอ Google Maps API key
- **ทางเลือก**
  1. **ลบ แล้วจดไว้ว่าเอากลับได้จาก commit ไหน (แนะนำ):** คงคอมเมนต์ 1 บรรทัดว่า "SDK map ที่มีช่องค้นหาอยู่ใน commit `705ba35`"
  2. **คงไว้ แล้วกด Accept ใน Sonar**

---

## C. ต้องตัดสินใจ / แนะนำไม่แก้ (19 ตัว)

### C1. `setDisabledState(isDisabled)` — 10 ตัว · แนะนำ **กด Won't fix / False positive**

- dropdown, input-date, input-email, input-number, input-password, input-phone-format, input-phone, input-text, input, textarea
- เป็นเมธอดของ interface `ControlValueAccessor` ที่ Angular เรียกเองด้วย `isDisabled` จึงแยกเป็น 2 เมธอดไม่ได้
- ข้อความสำหรับกดใน Sonar:
  > `setDisabledState(isDisabled: boolean)` is the Angular `ControlValueAccessor` contract; Angular calls it with the flag, so it cannot be split into two methods.

### C2. กล่อง scroll ของตารางใน `list-user-inspected.component.html` บรรทัด 53 — 2 ตัว ⚠ ต้องเลือก

- `<div class="table-scroll" tabindex="0" role="region" aria-label="…">` คือรูปแบบที่ตั้งใจทำ เพื่อให้คนที่ใช้คีย์บอร์ดเลื่อนตารางได้
- **ทางเลือก**
  1. **(แนะนำ)** เปลี่ยน `div` เป็น `<section>` แล้วตัด `role="region"` ออก (section ที่มี `aria-label` ถือเป็น region อยู่แล้ว) → ปิด issue เรื่อง region ได้ ส่วน `tabindex` คงไว้ แล้วกด Accept พร้อมเหตุผลว่าเป็น scrollable region ที่ต้อง focus ได้
     - ต้องเช็กว่าไม่มี CSS ที่เลือก `div.table-scroll` (ถ้ามีต้องแก้ตาม)
  2. ลบ `tabindex` ออก → คีย์บอร์ดจะเลื่อนตารางไม่ได้ ไม่แนะนำ

### C3. สีตัวอักษรตัดกับพื้นหลังไม่พอ (contrast) — 3 ตัว ⚠ ต้องให้ทีม/ดีไซน์ตัดสิน

- `list-user-inspected.component.scss`, `user-inspected-dialog.component.scss`, `input-date.component.scss`
- ถ้าแก้ **สีจะเปลี่ยนให้เห็นจริง** ต้องเลือกสีใหม่ที่ผ่านเกณฑ์ (ratio ≥ 4.5:1) หรือกด Accept
- ถ้าจะแก้ ผมจะหาว่าคู่สีไหนที่ไม่ผ่าน แล้วเสนอสีที่ใกล้เคียงที่สุดที่ผ่านเกณฑ์มาให้ดูก่อน

---

## วิธีทดสอบ

1. baseline: `tsc` / `ng build` ผ่าน · เทสต์ 1052/1053 (fail อยู่แล้ว 1 ตัว) · รัน 2 รอบ
2. **A1 / A2 / A3-9:** compile template เดิมเทียบกับของใหม่ (ตัดคอมเมนต์ออกก่อน) ต้องต่างแค่จุดที่ตั้งใจแก้
3. **A3-1 (ternary) / A3-7 (regex):** golden test เทียบโค้ดเดิมกับใหม่ · regex ไล่ครบทุกอักขระ
4. **B1:** spec เดิมต้องผ่านทุกตัว (URL และ params เหมือนเดิม)
5. **B2:** เทียบ CSS ที่ compile แล้ว
6. `tsc` / `ng build` ผ่าน · เทสต์ 2 รอบเท่ากับ baseline
7. ลองบนหน้าเว็บ: หน้าดูผู้ใช้หน่วยรับตรวจ, dialog ไม่อนุมัติ, dashboard (ตัวเลข), footer, หน้า login, หน้าค้นหาเอกสาร (iframe ต้องไม่มีขอบ), ตารางผู้ใช้หน่วยรับตรวจ, หน้าหน่วยรับตรวจเดียวกัน / การยื่นหน่วยรับตรวจ (หน้าตาตาราง), ช่องรหัสผ่าน (พิมพ์ภาษาไทยได้เหมือนเดิม), คำขอแก้ไข (สถานะ / ประเภท)
