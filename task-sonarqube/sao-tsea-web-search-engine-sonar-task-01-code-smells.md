# sao-tsea-web-search-engine — Sonar code smells (13 ตัว)

- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-tsea-web-search-engine` (Angular) · branch `main` · อ้างอิง commit `c253cc7`
- **ที่มา:** รายการที่เจ้าของส่งมา (2026-11-27) · **สถานะ: ✅ แก้ครบ 13 ตัวแล้ว (2026-11-27) · ยังไม่ได้ commit**
  - `tsc` ผ่าน · `ng build` ผ่าน (`strictTemplates` เปิดอยู่ ใน bundle มี output `searchSubmit` และมี listener ฝั่งหน้า embled ครบ)
  - `ng test`: ผ่าน 49/51 **เท่ากับก่อนแก้** · 2 ตัวที่ fail (`CardOrListViewComponent`: ไม่มี provider ของ `HttpClient`) fail อยู่แล้วตั้งแต่ก่อนแก้ และไม่เกี่ยวกับไฟล์ในรอบนี้
- **ห้าม commit** `src/environments/environment.ts` (เป็นไฟล์ที่แก้ไว้ใช้บนเครื่อง)

## A. มี `ngOnDestroy` แต่ไม่ได้ประกาศ `OnDestroy` (2 ตัว)

class มีเมธอด `ngOnDestroy()` อยู่แล้ว แต่ `implements` ใส่ไว้แค่ `OnInit` ซึ่ง Angular เรียก hook นี้อยู่แล้วไม่ว่าจะประกาศหรือไม่ การเพิ่ม interface จึงไม่ทำให้การทำงานเปลี่ยน

| # | ไฟล์ | วิธีแก้ |
|---|---|---|
| A1 | `apps/search-engine/components/alert-dialog/alert-dialog.component.ts` บรรทัด 33 | import `OnDestroy` แล้วเปลี่ยนเป็น `implements OnInit, OnDestroy` |
| A2 | `apps/search-engine/components/custom-display-dialog/custom-display-dialog.component.ts` บรรทัด 17 | แก้แบบเดียวกัน |

## B. `ngOnInit` ว่างเปล่า (10 ตัว)

ลบเมธอด `ngOnInit` ที่ว่างทิ้ง ลบ `OnInit` ออกจาก `implements` และลบ import `OnInit` (ลบเฉพาะเมื่อไม่มีที่อื่นใช้) เมธอดว่างไม่ได้ทำอะไรอยู่แล้ว ลบไปการทำงานก็เหมือนเดิม ส่วน spec ที่เรียก `ngOnInit` มีแค่ของ `card-or-list-view` ซึ่งไม่อยู่ในรายการนี้

| # | ไฟล์ | บรรทัด |
|---|---|---|
| B1 | `modules/embled/embled.component.ts` | 15 |
| B2 | `layout/components/navbar/navbar-menu/navbar-menu.component.ts` | 27 |
| B3 | `layout/components/navbar/navbar-mobile/navbar-mobile-submenu/navbar-mobile-submenu.component.ts` | 27 |
| B4 | `layout/components/navbar/navbar-mobile/navbar-mobilecomponent.ts` | 25 |
| B5 | `layout/components/navbar/navbar-submenu/navbar-submenu.component.ts` | 26 |
| B6 | `layout/components/sidebar/sidebar-menu/sidebar-menu.component.ts` | 33 |
| B7 | `layout/components/sidebar/sidebar-submenu/sidebar-submenu.component.ts` | 27 |
| B8 | `modules/manage/manage.component.ts` | 13 |
| B9 | `manage/pages/form/detail/form-detail.component.ts` | 34–36 (ข้างในมีแค่บรรทัดว่าง) |
| B10 | `manage/pages/form/form.component.ts` | 29–31 (ข้างในมีแค่บรรทัดว่าง) |

- `constructor() {}` ที่ว่างอยู่ใน B1, B5, B8 นั้น Sonar ไม่ได้แจ้ง จึงไม่แตะ

## C. `@Output() search` ตั้งชื่อซ้ำกับ DOM event (1 ตัว)

- อยู่ที่ `apps/search-engine/components/search/search-input-panel/search-input-panel.component.ts` บรรทัด 136: `@Output() search`
- มีที่ใช้แค่ที่เดียวคือ `embled/pages/result/search-engine.component.html` บรรทัด 105: `<div search-input-panel (search)="submit($event)" …>`
- **วิธีแก้:** เปลี่ยนชื่อเป็น `searchSubmit` โดยต้องแก้ 2 ไฟล์พร้อมกัน
  - ไฟล์ `.ts`: บรรทัด 136 และ `this.search.emit` บรรทัด 700
  - ไฟล์ `.html`: เปลี่ยนเป็น `(searchSubmit)="submit($event)"`
- **ผลต่อการทำงาน:** เหมือนเดิม
  - ข้อมูลที่ส่งออกไป `{ isFullTextSearch, search }` ไม่เปลี่ยน (key ชื่อ `search` ข้างใน object ยังคงชื่อเดิม)
  - ตรวจแล้วว่าข้างใน panel ไม่มี `<input type="search">` จึงไม่เคยมี DOM event ชื่อ `search` หลุดเข้ามาโดยไม่ตั้งใจ

## วิธีทดสอบ

1. `npx tsc -p tsconfig.app.json --noEmit` (หรือ `ng build`) ต้องผ่านโดยไม่มี error เพื่อยืนยันว่า import และการเปลี่ยนชื่อครบทุกที่
2. `ng test --watch=false` ต้องผ่านเหมือนก่อนแก้ (มี spec อยู่ 8 ไฟล์)
3. grep ดูว่าไม่เหลือ `(search)=` และ `this.search.emit` แล้ว
4. ลองบนหน้าเว็บ: เข้าหน้า embed/result → พิมพ์คำ → กดค้นหา → ต้องได้ผลลัพธ์เหมือนเดิม
