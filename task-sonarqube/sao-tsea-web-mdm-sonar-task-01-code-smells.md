# sao-tsea-web-mdm — Sonar code smells (13 ตัว)

- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-tsea-web-mdm` (Angular 16) · branch `master` · อ้างอิง commit `b4458b2`
- **ที่มา:** รายการที่เจ้าของส่งมา (2026-11-30) · **สถานะ: ✅ แก้ครบ 13 ตัว (2026-11-30) · ยังไม่ได้ commit**
  - C: ลบไฟล์ spec ว่าง 2 ไฟล์ (เจ้าของบอกให้แก้แบบที่ไม่กระทบ)
  - E: `(error)` บน `app-input-uploader` มี 4 จุด ไม่ใช่ 3 (หน้า expert-user ก็ใช้) แก้ครบทั้ง 4 จุด
  - **baseline ก่อนแก้:** `tsc` และ `ng build` ผ่าน · เทสต์รอบ 1: Chrome หลุดที่ 800/1053 (flaky) · รอบ 2: ผ่าน 1052/1053
    - ตัวที่ fail อยู่แล้ว: `HandleUserInspectedComponent updateStatus should show error and rollback status on error` (spy เมธอด `showErrorDialog` ที่ไม่มีอยู่จริง)
  - **ผลหลังแก้**
    - `tsc` และ `ng build` ผ่าน · grep ชื่อเดิมเหลือ 0 จุด
    - listener ใน bundle ก่อน/หลังเท่ากัน: `onClick` 34 → `clicked` 34 · `onSelect` 2 → `itemSelected` 2 · `error` (ของ uploader) 4 → `uploadError` 4
      - template มี `app-button` 35 จุด แต่ใน bundle มี 34 เพราะมีหน้าหนึ่งไม่ได้ถูก build ตั้งแต่ก่อนแก้
    - เทียบทั้ง bundle โดยแทนชื่อใหม่กลับเป็นชื่อเดิม: ต่างแค่ `ngOnDestroy(){}` ที่ลบในกลุ่ม B · chunk 898 ต่างแค่ชื่อตัวแปรที่ minifier ตั้งใหม่ (61 จุด ขนาดไฟล์เท่ากัน) · CSS เหมือนเดิมทุกไบต์
    - เทสต์ 2 รอบ: ผ่าน 1052/1053 ทั้งสองรอบ เท่ากับ baseline (ตัวที่ fail คือตัวเดิม)
- **ก่อนแก้ต้องเตรียม:**
  - ยังไม่มี `node_modules` ต้องรัน `npm ci` ก่อน
  - เก็บ baseline ของ `npx tsc --noEmit -p tsconfig.json` และ `npm run unit-test` ไว้ โดยรันเทสต์ **2 รอบ** (ONBOARDING บอกว่ามีเทสต์ flaky อยู่แล้ว)
  - ห้ามกรองไฟล์ด้วย `grep -v spec` เพราะคำว่า `inspected` มี spec อยู่ข้างใน ต้องใช้ `grep -v "\.spec\.ts"` แทน

## สรุป

| กลุ่ม | จำนวน | ความเสี่ยง | สรุปวิธีแก้ |
|---|---|---|---|
| A. มี `ngOnDestroy` แต่ไม่ได้ประกาศ `OnDestroy` | 7 | ไม่มี | เพิ่ม `implements OnDestroy` |
| B. `ngOnDestroy` ว่าง | 1 | ไม่มี | ลบเมธอดทิ้ง |
| C. ไฟล์ spec ว่าง (0 ไบต์) | 2 | ไม่มี | ลบไฟล์ หรือเขียนเทสต์ให้ ⚠ ต้องเลือก |
| D. ชื่อ output ขึ้นต้นด้วย `on` | 2 | ต่ำ (ต้องแก้ทุกที่ที่ใช้) | เปลี่ยนชื่อ |
| E. ชื่อ output ซ้ำกับ DOM event | 1 | ต่ำ (ต้องแก้ทุกที่ที่ใช้) | เปลี่ยนชื่อ |

## A. ประกาศ `OnDestroy` (7 ตัว)

ทุกไฟล์มี `ngOnDestroy()` อยู่แล้ว แต่ `implements` ใส่ไว้แค่ `OnInit` วิธีแก้คือเพิ่ม `OnDestroy` ใน import ของ `@angular/core` และใน `implements`

| # | ไฟล์ (ใต้ `src/app/modules/apps/features/`) | บรรทัด class |
|---|---|---|
| A1 | `manage-auditor-user/auditor-company/.../handle-auditor-company.component.ts` | 63 |
| A2 | `manage-auditor-user/auditor-user/.../handle-auditor-user.component.ts` | 78 |
| A3 | `manage-expert-user/.../handle-expert-user.component.ts` | 62 |
| A4 | `manage-ref-docs/ref-docs/.../handle-ref-docs.component.ts` | 61 |
| A5 | `master/manage-doc-type/.../handle-doc-type.component.ts` | 46 |
| A6 | `master/manage-inspected-type/.../handle-inspected-type.component.ts` | 42 |
| A7 | `master/manage-law-type/.../handle-law-type.component.ts` | 48 |

- **ผลต่อการทำงาน:** ไม่มี เพราะ Angular เรียก `ngOnDestroy` อยู่แล้วแม้ไม่ได้ประกาศ interface

## B. `ngOnDestroy` ว่าง (1 ตัว)

- `manage-unit-inspected/unit-inspected/components/list-unit-inspected/list-unit-inspected.component.ts` บรรทัด 67: `ngOnDestroy(): void { /* intentionally empty */ }`
- **วิธีแก้:** ลบเมธอดนี้ ลบ `OnDestroy` ออกจาก `implements` และ import (`DestroyRef` ยังใช้อยู่ ให้คงไว้)
- ไม่มี spec ไหนเรียก `ngOnDestroy()` ของ component นี้ตรง ๆ
- **ผลต่อการทำงาน:** ไม่มี

## C. ไฟล์ spec ว่าง (2 ตัว) ⚠ ต้องเลือก

- `manage-same-unit-inspected/components/list-same-unit-inspected.component.spec.ts` (0 ไบต์)
- `manage-unit-inspected-submission/components/list-unit-inspected-submission.component.spec.ts` (0 ไบต์)
- component ของทั้งสองไฟล์มีอยู่จริง
- **ทางเลือก**
  1. **ลบไฟล์ spec ว่าง (แนะนำ):** ไม่มีเทสต์ไหนหายไป เพราะไฟล์ว่างอยู่แล้ว
  2. **เขียนเทสต์ "should create"** ให้แต่ละ component พร้อม mock service ที่ต้องใช้: ได้เทสต์เพิ่ม แต่ต้องดู dependency ของแต่ละ component ก่อน

## D. ชื่อ output ขึ้นต้นด้วย `on` (2 ตัว)

| # | ไฟล์ | เดิม | ใหม่ | ที่ต้องแก้ตาม |
|---|---|---|---|---|
| D1 | `shared/autocomplete/autocomplete.component.ts` บรรทัด 34 | `@Output() onSelect` | `itemSelected` | `this.onSelect.emit` บรรทัด 61 และ template 2 ไฟล์: `handle-ref-docs.component.html` บรรทัด 19, `dialog-sao.component.html` บรรทัด 22 |
| D2 | `shared/button/button.component.ts` บรรทัด 21 | `@Output() onClick` | `clicked` | `(onClick)=` **35 จุดใน 29 ไฟล์ html** และ `button.component.spec.ts` (`spyOn(component.onClick, 'emit')`) |

- D1 ไม่ใช้ชื่อ `selectionChange` เพราะมี output ชื่อนี้อยู่แล้วในไฟล์เดียวกัน
- D2 ไม่ใช้ชื่อ `click` เพราะจะไปซ้ำกับ DOM event

## E. ชื่อ output ซ้ำกับ DOM event (1 ตัว)

- `shared/input/input-uploader/input-uploader.component.ts` บรรทัด 26: `@Output() error` → `uploadError`
- ที่ต้องแก้ตาม: `this.error.emit` บรรทัด 49 และ template 3 ไฟล์ที่ใช้ `(error)="onFileUploadError($event)"`:
  - `handle-auditor-user.component.html` บรรทัด 109
  - `handle-ref-docs.component.html` บรรทัด 6
  - `dialog-docs.component.html` บรรทัด 34
- ใน spec ไม่มีที่ไหนอ้าง output `error` ของ uploader

**ผลต่อการทำงานของ D และ E:** ไม่มี ถ้าเปลี่ยนชื่อครบทุกที่
- ถ้าลืมแก้ที่ไหน ปุ่มหรือ event ตรงนั้นจะเงียบไปเฉย ๆ โดยไม่ error
- จึงต้องเช็กด้วย `strictTemplates` (ถ้าเปิดอยู่) ร่วมกับ grep หาชื่อเดิมให้ไม่เหลือ และเช็กใน bundle ว่ามี listener ครบตามจำนวน

## วิธีทดสอบ

1. `npx tsc --noEmit -p tsconfig.json` ต้องผ่าน (ตัวนี้เช็ก spec ด้วย ซึ่ง `ng build` ไม่เช็ก)
2. `ng build` ต้องผ่าน
3. grep ชื่อเดิม (`(onClick)`, `(onSelect)`, `onClick.emit`, `onSelect.emit`, `(error)` บน `app-input-uploader`) ต้องไม่เหลือ
4. นับจำนวน listener `clicked` / `itemSelected` / `uploadError` ใน bundle ให้ตรงกับจำนวนที่ใช้ใน template
5. `npm run unit-test` รัน 2 รอบ ผลต้องเท่ากับ baseline
   - ถ้าเลือก C1 จำนวน spec file จะลดลง 2 แต่จำนวนเทสต์ (`it`) เท่าเดิม
6. ลองบนหน้าเว็บ:
   - กดปุ่ม `app-button` ในหลาย ๆ หน้า เช่น บันทึก ยกเลิก เพิ่ม ต้องทำงานเหมือนเดิม
   - เลือกประเภทเอกสารในหน้าจัดการกฎหมาย/เอกสาร และใน dialog สำนักของหน่วยรับตรวจ
   - อัปโหลดไฟล์ผิดประเภทหรือไม่เลือกไฟล์ ต้องขึ้นข้อความ error เหมือนเดิม
