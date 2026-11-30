# sao-tsea-web-mdm — Sonar: ฟังก์ชันซับซ้อนเกิน / ซ้อนลึกเกิน (12 ตัว)

- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-tsea-web-mdm` · branch `master` · อ้างอิง `6ecf2b6` (task-01 commit แล้ว)
- **ที่มา:** รายการที่เจ้าของส่งมา (2026-11-30) · **สถานะ: ✅ ข้อ 1–6 commit แล้ว (`705ba35`) · ✅ ข้อ 7–12 แก้แล้ว 2026-11-30 ยังไม่ commit**
  - **ข้อ 7–12 (3 ไฟล์)**
    - `applyFieldRules`: ย้าย `depOk` / `enableCtrl` / `disableCtrl` / `setPhonePair` ออกมาเป็นเมธอด `fieldDependencyMet` / `enableFieldCtrl` / `disableFieldCtrl` / `setPhonePairEnabled` และย้ายกรณีสำนักไม่ตรงไปไว้ใน `applyPermissionGatedRules`
    - sidebar: เพิ่ม `applyExpandedState`, `markActiveMenu`, `markActiveSubMenu`, `activateFirstMenu`, `collapseMenuItem`, `expandActiveSubMenus`
    - มือถือ: เพิ่ม `markActiveMenu`, `markActiveSubMenu`, `activateFirstMenu`, `deactivateMenuItem`, `openIfSubMenuActive` แยกจาก sidebar เพราะ toggle ของสองตัวทำงานไม่เหมือนกัน
  - **golden เทียบกับโค้ดใน HEAD:** applyFieldRules 6,000 ชุด · เมนู 5 ฟังก์ชัน ฟังก์ชันละ 4,000 ชุด → ตรงทุกชุด
    - เทียบ state ของเมนูทั้งหมด, `activeMenuLabel`, localStorage ทุก key, การเรียก `window.open` และ error · ส่วน applyFieldRules เทียบ enabled/disabled ของทุก control และคู่เบอร์โทร
    - ลองแก้โค้ดใหม่ให้ผิดฟังก์ชันละจุด → เทสต์ fail ครบทั้ง 6 ข้อ
    - spec เก็บไว้ที่ `sao-tsea-local\golden-tests\web-mdm\zz-golden-medium.spec.ts`
  - sonarjs ทั้ง `src`: ไม่เหลือฟังก์ชันที่เกิน 15 · `tsc` / `ng build` ผ่าน · เทสต์ 2 รอบ ผ่าน 1052/1053 ทั้งสองรอบ เท่ากับ baseline
  - **ข้อ 1–6:** แก้ 5 ไฟล์ · รัน sonarjs ซ้ำแล้วไม่เหลือฟังก์ชันที่เกิน 15 ในไฟล์เหล่านี้ · ref-docs ซ้อนลึกสุดเหลือ 4 ชั้น
  - **golden test เทียบโค้ดเดิมกับใหม่: ตรงกันทุกชุด**
    - date pipe 8,140 ชุด (วันที่ ~800 ค่า × format 10 แบบ)
    - phone 6,013 ชุด
    - คอลัมน์ตาราง 2,048 ชุด (flag ครบทุก combination)
    - แถว dashboard 5,000 ชุด
    - แถวเอกสารอ้างอิง 5,000 ชุด
    - ลองแก้โค้ดใหม่ให้ผิดทั้ง 5 ตัวพร้อมกัน → เทสต์ fail ครบทั้ง 5 ข้อ (ยืนยันว่าเทสต์จับความต่างได้)
    - เก็บ spec ไว้ที่ `C:\Users\DaySz\Desktop\SAO\sao-tsea-local\golden-tests\web-mdm\zz-golden-lowrisk.spec.ts` (ถ้าจะรันซ้ำ ให้ก๊อปไปไว้ที่ `src/app/` แล้วใช้ `--include`)
  - **table `ngOnInit`:** เอาลูปใน `initColumnSearchControls()` กลับไปแทนที่จุดที่เรียก → ได้ `ngOnInit` เดิมตรงทุกตัวอักษร
  - `tsc` และ `ng build` ผ่าน · เทสต์ 2 รอบ ผ่าน 1052/1053 ทั้งสองรอบ เท่ากับ baseline
- Sonar ไม่บอกชื่อฟังก์ชัน ผมจึงรัน `eslint-plugin-sonarjs` (ติดตั้งไว้ใน scratchpad ไม่แตะ `package.json`) เพื่อหาตำแหน่ง ค่าที่ได้ห่างจาก Sonar 1–2 แต้ม จึงระบุฟังก์ชันได้ครบทุกตัว

## หลักการ

- **แยกโค้ดออกเป็นเมธอดย่อยอย่างเดียว ไม่เปลี่ยน logic** ลำดับการทำงาน เงื่อนไข และการใช้ `==` ต้องเหมือนเดิมทุกจุด
- ทุกฟังก์ชันจะทำ **golden test ชั่วคราว** โดยก๊อปโค้ดเดิมไว้ใน spec แล้วรันเทียบกับโค้ดใหม่ด้วย input จำนวนมาก (สุ่ม และไล่ครบทุกกรณี) ผลต้องตรงกันทุกชุด
  - เทียบทั้งค่าที่คืน, state ที่เปลี่ยน และ localStorage
  - เสร็จแล้วย้าย spec ออกไปเก็บที่ `sao-tsea-local\golden-tests\web-mdm\` ไม่เอาเข้า git

## รายการ

| # | ไฟล์ · ฟังก์ชัน | Sonar | spec เดิม | วิธีแยก | ความเสี่ยง |
|---|---|---|---|---|---|
| 1 | `date-th-pipe.pipe.ts` · `transform` | 23 | ไม่มี | แยกแต่ละ format (`dt`, `dts`, `d`, `time`, `dn`) เป็นเมธอดของตัวเอง ส่วน `transform` เหลือแค่เลือกว่าจะเรียกเมธอดไหน | ต่ำ · เป็น pure function เทียบได้ทุกกรณี |
| 2 | `input-phone.component.ts` · `onPhoneNumberChange` | 17 | มี (12 จุด) | ย้ายส่วนจัดรูปแบบเบอร์ไปไว้ใน `normalizePhoneNumber(value)` ซึ่งเป็น pure function ส่วนการ `setValue` คงไว้ที่เดิม | ต่ำ |
| 3 | `table/table.component.ts` · `ngOnInit` | 19 | ไม่มีเทสต์ตรง | ย้าย loop ที่สร้าง `searchControls` ของแต่ละคอลัมน์ไปไว้ใน `initColumnSearchControls()` ลำดับการเรียกเหมือนเดิม | ต่ำ |
| 4 | `table/table.component.ts` · `updateDisplayedColumns` | 17 | มี (7 จุด) | ย้ายคอลัมน์ปุ่ม (edit / sendemail / view / approve / reject / files) ไปไว้ในเมธอดที่คืน array ลำดับคอลัมน์ต้องเหมือนเดิม | ต่ำ · flag มี 9 ตัว ไล่ครบทุก combination ได้ |
| 5 | `super-admin-dashboard.component.ts` · callback ใน `processData` (`.map(system => …)`) | 17 | ไม่มีเทสต์ตรง | ย้ายไปไว้ใน `toSystemRow(system)` และใช้ helper `countText(value, fallback)` แทน ternary `!== null && !== undefined ? String(…) : …` ที่ซ้ำกัน 8 ครั้ง | ต่ำ |
| 6 | `table-unit-ref-docs.component.ts` · callback ใน `loadUnitRefDocsData` | ฟังก์ชันซ้อน 5 ชั้น | มี | ย้าย callback ของ `.map(doc => …)` ไปไว้ใน `toRefDocsRow(doc, orgList)` และย้ายการแปลงสถานะ BL/BK ไปไว้ใน `refDocsStatusLabel()` | ต่ำ |
| 7 | `handle-unit-inspected.component.ts` · `applyFieldRules` | 25 | มี (32 จุด) | ย้ายฟังก์ชันย่อยที่ประกาศอยู่ข้างใน (`depOk`, `enableCtrl`, `disableCtrl`, `setPhonePair`) ออกมาเป็นเมธอดของ class และย้ายส่วน "edit แต่สำนักไม่ตรงกัน" ไปไว้ใน `applyPermissionGatedRules()` | กลาง · เป็นฟอร์มหลักของระบบ แต่มี spec คลุมเยอะ |
| 8 | `navbar-mobile-menu.component.ts` · `loadActiveMenu` | 32 | ไม่มี | แยกเป็น `applySavedActiveMenu(label, route)` และ `activateDefaultMenu()` | กลาง · เมนูมือถือ |
| 9 | `navbar-mobile-menu.component.ts` · `toggleMenu` | 25 | ไม่มี | แยก loop ข้างในเป็นเมธอด reset เมนูอื่น และเมธอด "เปิดเมนูหลักถ้ามีเมนูย่อย active" | กลาง |
| 10 | `sidebar-menu.component.ts` · `loadExpandedMenu` | 16 | ไม่มี | แยกส่วนที่ใช้ค่าที่บันทึกไว้ออกเป็นเมธอด | กลาง · sidebar |
| 11 | `sidebar-menu.component.ts` · `loadActiveMenu` | 32 | ไม่มี | แยกแบบเดียวกับข้อ 8 | กลาง |
| 12 | `sidebar-menu.component.ts` · `toggleMenu` | 29 | ไม่มี | แยกแบบเดียวกับข้อ 9 | กลาง |

**ข้อควรระวัง: `toggleMenu` ของ sidebar กับของมือถือทำงานต่างกันเล็กน้อย จึงต้องแยกกันคนละตัว ห้ามรวมเป็นตัวเดียว**
- sidebar: มีเงื่อนไขเปิดลิงก์ภายนอก, สลับ expanded เฉพาะตอนที่เมนูยังไม่ active และปิด expanded ของเมนูอื่นด้วย
- มือถือ: สลับ expanded ทุกครั้ง และไม่ปิด expanded ของเมนูอื่น

## วิธีทดสอบ

1. **baseline:** `tsc` และ `ng build` ผ่าน · เทสต์ผ่าน 1052/1053 (ตัวที่ fail อยู่แล้วคือ `HandleUserInspectedComponent updateStatus …`) · รัน 2 รอบ
2. **golden test ชั่วคราวต่อฟังก์ชัน:**
   - **date pipe:** วันที่หลายรูปแบบ (string ISO, string มีเวลา/ไม่มีเวลา, `Date`, `Date` ที่ไม่ valid, ค่าว่าง) คูณกับทุก format และ format ที่ไม่รู้จัก
   - **phone:** สุ่มเบอร์ (มีหรือไม่มี +66, ขึ้นต้น 0, มีช่องว่าง, มีตัวอักษร, ยาวเกิน, `+`) คูณกับ country code หลายค่า เทียบทั้ง `phoneNumber` และค่าที่ `setValue`
   - **updateDisplayedColumns:** flag 9 ตัว ไล่ครบ 512 combination คูณกับ data ว่าง/ไม่ว่าง และมี/ไม่มี template
   - **dashboard row / ref-docs row:** สุ่มค่า null / undefined / 0 / ตัวเลข / สตริง
   - **applyFieldRules:** สุ่ม mode, ค่า permission รายฟิลด์, สำนักตรง/ไม่ตรง และค่า province / district แล้วเทียบสถานะ enabled/disabled ของทุก control
   - **เมนู (8–12):** สุ่มโครงเมนู (มี/ไม่มี children), state เดิม, localStorage ที่มี/ไม่มีค่า, item ที่คลิก (รวมลิงก์ภายนอก) แล้วเทียบ state ของเมนูทั้งหมด, localStorage และ `window.open`
   - ลองแก้โค้ดใหม่ให้ผิดนิดเดียว แล้วต้องเห็นเทสต์ fail ทุกชุด เพื่อยืนยันว่าเทสต์จับความต่างได้จริง
3. รัน sonarjs อีกรอบ: ทุกฟังก์ชันต้องได้ไม่เกิน 15 และต้องไม่มีฟังก์ชันที่ซ้อนเกิน 4 ชั้น
4. `tsc` และ `ng build` ต้องผ่าน · เทสต์ทั้งชุดรัน 2 รอบ ต้องได้ผลเท่ากับ baseline
5. ลองบนหน้าเว็บ:
   - เมนู sidebar และเมนูมือถือ: คลิกเปิด/ปิด, คลิกเมนูย่อย, refresh หน้าแล้วเมนูต้องจำสถานะเดิม และลองลิงก์ภายนอก
   - ฟอร์มหน่วยรับตรวจ: โหมดดู / เพิ่ม / ขอแก้ไข / แก้ไข ทั้งกรณีสำนักตรงและไม่ตรง, ช่องจังหวัด → อำเภอ → ตำบล ต้องเปิดตามลำดับ
   - ช่องเบอร์โทร, ตาราง (ค้นหารายคอลัมน์ และคอลัมน์ปุ่ม), dashboard super admin, ตารางเอกสารอ้างอิงของหน่วยรับตรวจ และการแสดงวันที่ภาษาไทย

## ถ้าต้องย้อน
แยก commit ตามไฟล์หรือรวมเป็น commit เดียวก็ได้ ย้อนได้ด้วย `git revert`
