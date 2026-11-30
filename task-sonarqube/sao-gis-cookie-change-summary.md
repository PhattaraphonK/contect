**สรุปการแก้ cookie ของ gis (Sonar Security Hotspots) · commit `9a8ef8d` (main)**

**ปัญหาที่ Sonar แจ้ง (6 ตัว)**
- ปิด CSRF ใน `WebSecurityConfig` (High)
- cookie `x-ds` ไม่มี `Secure` ×3 และไม่มี `HttpOnly` ×2

gis ใช้ cookie `x-ds` (JWT) เป็นตัวยืนยันตัวตน ซึ่ง browser แนบให้เองทุก request เลยเปิดช่องให้เกิด CSRF ได้จริง ถึงจะเป็นเว็บภายในก็ตาม เพราะเว็บข้างนอกสั่ง browser ของพนักงานให้ยิงเข้ามาได้ โดยเฉพาะบน Firefox ซึ่งไม่ได้ตั้ง SameSite ให้เองแบบ Chrome

**ที่แก้ (2 ไฟล์)**
1. `HttpCookie.java`: cookie `x-ds` ทั้งตอน login และ logout เพิ่ม `setSecure(true)` กับ `setHttpOnly(true)`
2. `CookieSameSiteConfig.java` (ไฟล์ใหม่): ตั้ง Tomcat ให้ใส่ `SameSite=Lax` ทุก cookie (รวม JSESSIONID) เพื่อให้ browser ไม่ส่ง cookie ไปกับ POST ที่มาจากเว็บอื่น

ชื่อ cookie, ค่า, อายุ 30 นาที และ path เหมือนเดิมทุกอย่าง ส่วน `csrf().disable()` ยังคงไว้ ไม่ต้องแก้ ajax ฝั่งหน้าเว็บ

**ผลที่ได้**
- **กัน CSRF:** เว็บอื่นยิง POST แก้ข้อมูลแทนผู้ใช้ไม่ได้แล้ว เช่น `/deletedata`, `/upfile`
- **`HttpOnly`:** JavaScript อ่าน token ไม่ได้ เช็กแล้วว่าหน้าเว็บ gis ไม่ได้อ่าน `x-ds` เอง
- **`Secure`:** cookie ส่งผ่าน https เท่านั้น (gis ทุก env เป็น https)

**ทดสอบแล้ว**
- header `Set-Cookie` เทียบกับก่อนแก้ เหมือนเดิมทุกตัวอักษร ต่อท้ายแค่ `; Secure; HttpOnly; SameSite=Lax`
- unit test ทั้งชุดผ่าน 106/106
- รันแอปจริงต่อ UAT แล้วได้ header ตามที่ตั้งใจ เช่น `x-ds=; Secure; HttpOnly; SameSite=Lax`

**สิ่งที่ต้องระวัง / ฝากช่วยดู**
- ถ้ามี env ไหนเปิด gis ผ่าน **http** (ที่ไม่ใช่ localhost) login จะไม่ติด เพราะ cookie แบบ Secure ไม่ถูกส่ง
- หลัง deploy ควรลอง login → ใช้แผนที่ → logout ทั้ง Chrome และ Firefox
- ใน Sonar ตัว CSRF ยังขึ้นอยู่เพราะ `csrf().disable()` ยังอยู่ ต้องกด **Safe** พร้อมเหตุผลว่าใช้ SameSite=Lax กันแทน
- ถ้ามีปัญหา ย้อนได้ด้วย `git revert 9a8ef8d`
