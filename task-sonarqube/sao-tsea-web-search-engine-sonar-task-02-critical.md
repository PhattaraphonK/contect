# sao-tsea-web-search-engine — Sonar Critical (12 ตัว)

- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-tsea-web-search-engine` · branch `main`
- **ที่มา:** รายการ Critical ที่เจ้าของส่งมา (2026-11-27) · **สถานะ: ✅ แก้ครบแล้ว (2026-11-27) · ยังไม่ได้ commit**
  - 10 ตัวที่เป็น `ngOnInit` เจ้าของ commit ไปแล้วเป็น `0383bc3` · scan ใหม่เหลือ 2 ตัว ซึ่งแก้ในรอบนี้
  - **ผลเทียบกับโค้ดเดิม:** 30,024 ชุด ตรงกันทุกชุด (มีไฮไลต์จริง 1,820 ชุด ครอบ HTML 4,609 ชุด โยน error 5,961 ชุด)
    - เทียบทั้ง HTML ที่ได้, ค่าใน `source` หลังเรียก และ error · ข้อความ error ต่างกันแค่ชื่อตัวแปร จึง normalize ก่อนเทียบ
    - ลองแก้ pipe ใหม่ให้ผิดเล็กน้อย (ตัดช่องว่างท้ายข้อความ) เทสต์ fail 35 ชุด ยืนยันว่าเทสต์จับความต่างได้จริง
    - เก็บ spec ไว้นอก repo ที่ `C:\Users\DaySz\Desktop\SAO\sao-tsea-local\golden-tests\web\zz-highlight-golden.spec.ts` ถ้าจะใช้ซ้ำ ให้ก๊อปเข้า `src/app/core/utils/pipes/` แล้วรันด้วย `--include` จากนั้นลบออก
  - `tsc` ผ่าน · `ng build` ผ่าน · `ng test` ผ่าน 49/51 เท่าเดิม

## สรุป

| กลุ่ม | จำนวน | สถานะ |
|---|---|---|
| `ngOnInit` ว่าง (embled, navbar ×4, sidebar ×2, manage, form-detail, form) | 10 | ✅ แก้แล้วใน task-01 กลุ่ม B (ยังไม่ commit) จะหายเมื่อ scan รอบหน้า |
| `highlight-text-dynamic-pipe.pipe.ts` ซับซ้อนเกิน (Cognitive Complexity 21 > 15) | 1 | ⏳ ต้องแก้ |
| `profile-menu.component.html` มี id `personIcon` ซ้ำ | 1 | ⏳ ต้องแก้ |

## 1. id `personIcon` ซ้ำ

- ไฟล์: `layout/components/navbar/profile-menu/profile-menu.component.html`
  - บรรทัด 5: ไอคอนบนปุ่มโปรไฟล์
  - บรรทัด 26: ไอคอนใน dropdown
- ตรวจทั้ง repo แล้ว (ts / scss / html / assets) **ไม่มีที่ไหนใช้ `personIcon` เลย** ไม่ว่าจะเป็น CSS `#personIcon`, `getElementById` หรือ test
- **วิธีแก้:** ลบ `id="personIcon"` ที่บรรทัด 26 ออก (ตัวแรกคงไว้)
- **ผลต่อการทำงาน:** ไม่มี เพราะไม่มีอะไรอ้าง id นี้

## 2. ลดความซับซ้อนของ highlight pipe (21 → ไม่เกิน 15)

ไฟล์ `core/utils/pipes/highlight-text-dynamic-pipe.pipe.ts` ใช้ที่ `card-or-list-view.component.html` (การ์ดหรือรายการผลค้นหา)

**ต้องได้ผลเหมือนเดิมทุกตัวอักษร:** นี่คือเวอร์ชันไฮไลต์ที่เจ้าของเลือกให้ย้อนกลับมาใช้ จึงแยกโค้ดออกเป็นฟังก์ชันย่อยอย่างเดียว ห้ามเปลี่ยน logic

แยกออกเป็นเมธอดย่อยแบบนี้:

| เมธอดใหม่ | ทำอะไร (ย้ายมาจากโค้ดเดิม) |
|---|---|
| `parseSource(source)` | ถ้า source เป็น string ให้ลอง `JSON.parse` ถ้า parse ไม่ได้ให้ใช้ string เดิม (บรรทัด 23–29) |
| `toHighlightArray(value)` | ถ้าเป็น object ให้ใช้เลย ไม่ใช่ก็ `JSON.parse` ถ้า error ให้คืน `[]` (โค้ดนี้ซ้ำกัน 2 ที่ คือบรรทัด 37–47 และ 72–83) |
| `highlightOne(text, highlighted)` | เปลี่ยน `<em>` เป็น `<span style="background-color: yellow;">` แล้ว replace (โค้ดนี้ซ้ำกัน 3 ที่ คือบรรทัด 50–57, 87–94 และ 114–121) |
| `transformKeyValue(source, highlight)` | กรณีที่ source มี `key` (บรรทัด 31–64) |
| `highlightField(source, key, value)` | กรณี object ทั่วไปทีละ field รวมการครอบ `<style>` สำหรับ `source_type` แบบ HTML (บรรทัด 68–125) |

จุดที่ต้องคงไว้ให้เหมือนเดิมเป๊ะ:
- กรณี `key`: `source.value` ถูกเขียนทับ**เฉพาะเมื่อมีคำไฮไลต์อย่างน้อย 1 คำ** ถ้า array ว่าง ค่าเดิมที่ยังมี tag HTML จะถูกคงไว้
- pipe นี้**แก้ค่าใน object `source` ที่ส่งเข้ามาด้วย** ต้องคงพฤติกรรมนี้ไว้
- ข้อความ `<style>` ต้องเหมือนเดิมทุกตัวอักษร รวมช่องว่างและการขึ้นบรรทัด
- กรณี error เช่น ค่า `null` หรือข้อมูลที่ไม่ใช่ string ต้องโยน error ที่เดิม

**ผลต่อการทำงาน:** ไม่มี ค่าความซับซ้อนของ `transform` จะลดเหลือประมาณ 7

## วิธีทดสอบ

1. **ทดสอบเทียบกับของเดิม (snapshot):** ก๊อปโค้ดเดิมไว้เป็น `OldPipe` ใน spec ชั่วคราว แล้วรันเทียบกับของใหม่ด้วย input หลายพันชุด
   - input มีทั้งกรณี key/value, object หลาย field, `source_type` แบบ HTML ที่มีและไม่มี `<head>`, highlight ที่เป็น array / JSON string / JSON เสีย, คำที่มีอักขระพิเศษของ regex, ภาษาไทย, ค่าว่าง และ null
   - เทียบ 3 อย่าง: HTML ที่ได้, ค่าใน `source` หลังเรียก pipe, และ error ที่โยนออกมา **ต้องเหมือนกันทุกชุด**
   - เทสต์เสร็จแล้วลบ spec ทิ้ง ไม่เอาเข้า git
2. `tsc` และ `ng build` ต้องผ่าน
3. `ng test` ต้องผ่าน 49/51 เท่าเดิม (2 ตัวที่ fail อยู่แล้วคือ `CardOrListViewComponent` ไม่มี `HttpClient`)
4. ลองบนหน้าเว็บ: ค้นคำว่า "มาตรา" ไฮไลต์ต้องขึ้นเหมือนเดิม

## ถ้าต้องย้อน
แก้ทั้งหมดอยู่ในไฟล์เดียว ย้อนได้ด้วย `git revert <commit>` หรือ `git restore --source=c253cc7 src/app/core/utils/pipes/highlight-text-dynamic-pipe.pipe.ts`
