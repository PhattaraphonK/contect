# sao-tsea-web-search-engine — Sonar: element ที่คลิกได้แต่ใช้คีย์บอร์ดไม่ได้ (16 ตัว)

- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-tsea-web-search-engine` · branch `main`
- **ที่มา:** รายการที่เจ้าของส่งมา (2026-11-30) · **สถานะ: ✅ แก้ครบ 16 จุดด้วยแบบ 2 (ไม่มีผลต่อการทำงาน) ตามที่เจ้าของเลือก · ยังไม่ได้ commit**
  - ใส่ `(keydown.enter)` ที่เรียกคำสั่งเดียวกับ `(click)` ไม่ได้ใส่ `tabindex` / `role` จึงยังกด Tab ไปถึงไม่ได้เหมือนเดิม
  - จุด 1–12: สคริปต์ตรวจแล้วว่าข้างในไม่มีอะไรที่ focus ได้ (input / button / a / routerLink / tabindex) → keydown ไม่มีทางเกิด การทำงานจึงเหมือนเดิม 100%
  - จุด 13–16 (เมนู): ใส่ตัวกัน `$event.target === $event.currentTarget && …` เพราะ keydown จาก link ข้างในจะถูกข้าม จึงไม่มีผลเหมือนกัน
  - **ผลทดสอบ**
    - `tsc` และ `ng build` ผ่าน
    - template ต่างจากเดิมแค่ attribute `(keydown.enter)` 16 จุด
    - ใน bundle มี 15 จุด เพราะหน้า user-activity ไม่ได้ถูก build (route ถูกคอมเมนต์ไว้ใน `apps-routing.module.ts`)
    - `ng test` ผ่าน 49/51 เท่าเดิม
  - ถ้าวันหลังอยากให้ใช้คีย์บอร์ดได้จริง (แบบ 1): เพิ่มแค่ `tabindex="0" role="button"` ที่ 16 จุดนี้ เพราะ handler ใส่ไว้ครบแล้ว
- Rule: element `<div>` / `<span>` / `<li>` ที่มี `(click)` ต้องมี key event ด้วย เพื่อให้คนที่ใช้คีย์บอร์ดแทนเมาส์กดได้

## ทั้ง 16 จุด

ทุกจุดเป็นปุ่มจริง (เปิด/ปิด, เลือกเมนู, แท็บ) ไม่มีจุดไหนเป็นพื้นหลังสำหรับคลิกเพื่อปิด

| # | ไฟล์ | บรรทัด | หน้าที่ | ข้างในมี link / button ไหม |
|---|---|---|---|---|
| 1 | `card-or-list-view.component.html` | 32 | ขยาย/ย่อการ์ด (`toggleExpand`) | ไม่มี |
| 2 | `card-or-list-view.component.html` | 81 | ขยาย/ย่อ (`toggleExpand`) | ไม่มี |
| 3 | `search-input-panel.component.html` | 47 | เปิด/ปิดช่องกรอก | ไม่มี |
| 4 | `user-activity.component.html` | 19 | ปุ่มค้นหา (`search()`) | ไม่มี |
| 5 | `sign-in.component.html` | 32 | แสดง/ซ่อนรหัสผ่าน | ไม่มี |
| 6 | embled `search-engine.component.html` | 8 | เปิด/ปิดกล่องค้นหา | ไม่มี |
| 7 | 〃 | 26 | ล้าง template ค้นหา | ไม่มี |
| 8 | 〃 | 68 | เปิด/ปิดเมนูมุมมอง | ไม่มี |
| 9 | 〃 | 86 | เลือกมุมมอง (การ์ด/รายการ) | ไม่มี |
| 10 | 〃 | 157 | แท็บกรองตาม index | ไม่มี |
| 11 | 〃 | 162 | แท็บไฟล์ | ไม่มี |
| 12 | `profile-menu.component.html` | 37 | ออกจากระบบ (`logout()`) | ไม่มี |
| 13 | `sidebar-menu.component.html` | 13 | เปิด/ปิดเมนู | ⚠ มี `<button>` (ลูกศร) |
| 14 | `sidebar-submenu.component.html` | 5 | เปิด/ปิดเมนูย่อย | ⚠ มี `<a routerLink>` และ `<button>` |
| 15 | `navbar-mobile-menu.component.html` | 11 | เปิด/ปิดเมนู (มือถือ) | ⚠ มี `<a>` และ `<button>` |
| 16 | `navbar-mobile-submenu.component.html` | 6 | เปิด/ปิดเมนูย่อย (มือถือ) | ⚠ มี `<a routerLink>` และ `<button>` |

## วิธีแก้ (เลือก 1 แบบ)

### แบบ 1 (แนะนำ): ทำให้ใช้คีย์บอร์ดได้จริง

เพิ่ม 3 อย่างบนทุก element:

```html
<div (click)="toggleExpand(item)" (keydown.enter)="toggleExpand(item)" tabindex="0" role="button" …>
```

- `tabindex="0"`: กด Tab แล้วหยุดที่ element นี้ได้
- `role="button"`: screen reader อ่านว่าเป็นปุ่ม
- `(keydown.enter)`: เรียกคำสั่งเดียวกับ `(click)` ถ้าใน `(click)` มีหลายคำสั่ง เช่น `tabView = 'search'; filterByIndex(item.key);` ก็ใส่ทั้งชุดเหมือนกัน

**จุด 13–16 (เมนู) ต้องกันการทำงาน 2 ครั้ง**
- ข้างในมี link หรือ button ที่ Tab ไปถึงได้ ถ้ากด Enter ที่ link ข้างใน browser จะยิงทั้ง click และ keydown ขึ้นมาที่ div → เมนูจะเปิดแล้วปิดทันที
- กันด้วย `(keydown.enter)="$event.target === $event.currentTarget && toggleMenu(item)"` ให้ทำงานเฉพาะตอนที่ focus อยู่ที่ div เอง

**ผลต่อการทำงาน**
- ใช้เมาส์: เหมือนเดิม
- ใช้คีย์บอร์ด: กด Tab จะหยุดที่ปุ่มเหล่านี้เพิ่มขึ้น 16 จุด และกด Enter แล้วทำงานได้ ซึ่งเป็นการเปลี่ยนที่ตั้งใจ
- อาจเห็นกรอบ focus เวลากด Tab (เป็นค่า default ของ browser และไม่ขึ้นตอนคลิกด้วยเมาส์)

### แบบ 2: ใส่แค่ `(keydown.enter)` อย่างเดียว

- Sonar จะหาย แต่ div/span ยังกด Tab ไปถึงไม่ได้ จึงใช้คีย์บอร์ดไม่ได้จริงอยู่ดี
- จุด 1–12 การทำงานไม่เปลี่ยนเลย ส่วนจุด 13–16 ยังต้องใส่ตัวกันเหมือนแบบ 1
- ไม่แนะนำ เพราะเป็นการแก้ให้ Sonar ผ่านอย่างเดียว

### แบบ 3: ไม่แก้ กด Accept / Won't fix ใน Sonar

## วิธีทดสอบ (แบบ 1)

1. `tsc` และ `ng build` ต้องผ่าน · `ng test` ต้องผ่าน 49/51 เท่าเดิม
2. compile template เทียบกับของเดิม: ต้องต่างแค่ attribute ที่เพิ่มเข้าไป
3. ลองบนหน้าเว็บด้วยเมาส์: ทุกจุดต้องทำงานเหมือนเดิม โดยเฉพาะเมนู sidebar / มือถือที่ต้องเปิดปิดครั้งเดียวต่อการคลิก 1 ครั้ง
4. ลองด้วยคีย์บอร์ด: กด Tab ไปที่ปุ่ม แล้วกด Enter ต้องทำงาน
   - เมนู: Tab ไปที่ link ในเมนูย่อย แล้วกด Enter ต้องไปหน้านั้นได้ และเมนูต้องไม่เปิดปิดซ้ำ
