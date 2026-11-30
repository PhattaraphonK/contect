# sao-gis — Security Hotspots (6)

- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-gis` (Spring Boot 2.3 / Java 8) · อ้างอิง `a819d7c`
- **ที่มา:** ภาพหน้าจอ Sonar จากเจ้าของ (2026-11-27) · **ยังไม่แก้ / ยังไม่กด review**

| # | ไฟล์ | Hotspot | Rule | ผลตรวจ |
|---|---|---|---|---|
| 1 | `security/WebSecurityConfig.java` L53 | ปิด CSRF (High) | java:S4502 | ⚠ **ไม่ Safe** — ต่างจาก search engine |
| 2–4 | `security/HttpCookie.java` L15, L19, L26 | cookie ไม่มี `Secure` (Low) | java:S2092 | ⚠ ควรแก้ |
| 5–6 | `security/HttpCookie.java` | cookie ไม่มี `HttpOnly` (Others) | java:S3330 | ⚠ ควรแก้ (ทำได้ไม่กระทบหน้าเว็บ) |

## ข้อเท็จจริงจากโค้ด (ตรวจ 2026-11-27)

- **gis ยืนยันตัวตนด้วย cookie `x-ds`** (JWT จาก Keycloak) — `FilterCheck.getAuthentication` อ่าน cookie แล้วสร้าง authentication ให้ทุก request · ไม่ใช่ Bearer header แบบ search engine
- cookie สร้างใน `HttpCookie.add_cookie` (หลัง login, อายุ 30 นาที) และ `clear_cookie` (ตอน logout) · ไม่ได้ตั้ง `Secure`, `HttpOnly`, `SameSite`, `Path`
- **browser แนบ cookie ให้เองอัตโนมัติ** → CSRF เกิดได้จริง
- endpoint ที่แก้ข้อมูลได้และรับ `@RequestBody String` (ไม่บังคับ content-type): `/api/v1/deletedata` (ลบเอกสารใน ES), `/uploadfile/shp`, `/upfile`, `/editicon/shp`, `/polygon`, `/read_json` ฯลฯ
  - เว็บอื่นทำ `<form method=POST enctype="text/plain">` ยิงมาได้โดยไม่ต้องผ่าน CORS preflight
- **SameSite:** cookie ไม่ได้ตั้ง → Chrome/Edge ถือเป็น Lax (กัน POST ข้ามเว็บ) แต่ **Firefox / Safari ไม่บังคับ Lax** → ผู้ใช้ Firefox ที่ login gis ค้างไว้แล้วเปิดเว็บอันตราย อาจโดนยิง `/deletedata` แทนได้
- **HttpOnly:** JS ของ gis เองไม่ได้อ่าน `x-ds` (`document.cookie` มีแค่ในไลบรารี ol3/tinymce ไม่เกี่ยวกับ x-ds) → ตั้ง HttpOnly ได้โดยหน้าเว็บไม่พัง
- **Secure:** HSTS ถูกปิด (`httpStrictTransportSecurity().disable()`) → ถ้ามีการเปิดผ่าน http แม้ครั้งเดียว token จะวิ่งแบบไม่เข้ารหัส
- `frameOptions().sameOrigin()` → gis ถูกฝัง iframe ได้เฉพาะ origin เดียวกัน

## ✅ แก้แล้ว (2026-11-27) · commit + push แล้ว `9a8ef8d` · CSRF เหลือรอกด Safe

- เจ้าของยืนยัน: gis เป็นเว็บภายใน เปิดผ่าน **https** ทุก environment
- **`HttpCookie.java`** (+7): cookie `x-ds` ทั้ง 3 จุด (add ×2, clear ×1) เพิ่ม `setSecure(true)` + `setHttpOnly(true)` ตรง ๆ ในเมธอด (ให้ Sonar เห็น) · ยังใช้ `response.addCookie` เหมือนเดิม → เทสต์เดิมไม่ต้องแก้
- **`CookieSameSiteConfig.java`** (ใหม่): ตั้ง `Rfc6265CookieProcessor.setSameSiteCookies("Lax")` ให้ Tomcat ที่ฝังในแอป (Tomcat 9.0.36) → ทุก cookie ได้ `SameSite=Lax` (JSESSIONID ด้วย)
  - ใช้ Tomcat แทน `ResponseCookie` เพราะไม่ต้องเปลี่ยนวิธีส่ง cookie และกันได้ทั้งแอป
- **ทดสอบ:**
  - เทสต์ชั่วคราว (เก็บไว้ที่ `sao-gis-local\tests\security\`): ให้ Tomcat สร้าง header จริงจากโค้ดเดิมเทียบโค้ดใหม่ → เหมือนเดิมทุกตัวอักษร ต่อท้ายแค่ `; Secure; HttpOnly; SameSite=Lax`
    - add: `x-ds=` / `x-ds=TOKEN; Max-Age=1800; Expires=…` · clear: `x-ds=`
  - เทสต์ทั้งชุด (JDK 8 ใน Docker): **106/106 ผ่าน** (105 เดิม + probe)
  - **รันแอปจริงบนเครื่องต่อ UAT** (`jars/gis-cookie.jar`, พอร์ต 80): ขึ้นใน 13 วินาที
    - `GET /gis/logout` → `Set-Cookie: x-ds=; Secure; HttpOnly; SameSite=Lax`
    - `GET /gis/` → `Set-Cookie: JSESSIONID=…; Path=/; HttpOnly; SameSite=Lax`
  - ⏳ **ให้เจ้าของลองผ่าน UI:** http://localhost/gis/ → login Keycloak → ใช้งานแผนที่ → logout ต้องหลุด · ลองทั้ง Firefox และ Chrome (browser ยอม cookie Secure บน localhost)
- **หลัง deploy + Sonar scan:** Secure ×3, HttpOnly ×2 ควรหาย · CSRF ยังขึ้น → กด **Safe** ด้วยข้อความ:
  > Authentication uses the x-ds cookie, which is now sent with SameSite=Lax (CookieSameSiteConfig), Secure and HttpOnly. Browsers do not attach a SameSite=Lax cookie to cross-site POST requests, so another site cannot make an authenticated state-changing request; GET endpoints do not change data. Internal application served over HTTPS only.

## ทางแก้ที่เสนอตอนแรก (ใช้ Tomcat config แทนแล้ว)

ส่ง cookie ด้วย `ResponseCookie` (มีใน Spring 5.2 ที่ gis ใช้) แทน `javax.servlet.http.Cookie` เพื่อใส่ได้ครบ:

```java
ResponseCookie.from("x-ds", token).maxAge(60 * 30).secure(true).httpOnly(true).sameSite("Lax").build()
// response.addHeader(HttpHeaders.SET_COOKIE, cookie.toString());
```

- คง name / value / อายุ / path (ไม่ใส่ Path เหมือนเดิม → browser ใช้ path ของ request เดิม) ให้เหมือนเดิมทุกอย่าง เพิ่มแค่ 3 attribute
- cookie ตอน clear ต้องตั้ง `Secure` / `SameSite` ให้ตรงกับตอน add ด้วย ไม่งั้นบาง browser ไม่ยอมเขียนทับ → logout ไม่หลุด
- **ผลต่อ hotspot:**
  - Secure ×3, HttpOnly ×2 → หายเพราะแก้แล้ว
  - CSRF → ยังขึ้น (เพราะยัง `csrf().disable()`) แต่กด **Safe** ได้ด้วยเหตุผล: cookie เป็น `SameSite=Lax` → browser ไม่ส่ง cookie กับ POST ที่มาจากเว็บอื่น
- **ทางที่หนักกว่า (ไม่แนะนำตอนนี้):** เปิด CSRF token ของ Spring → ต้องแก้ทุก ajax ในหน้าเว็บ gis ให้ส่ง token

## ต้องถามเจ้าของก่อนแก้
- ทุก environment ของ gis (dev / uat / trial / prod) เปิดผ่าน **https** หมดใช่ไหม? ถ้ามีที่เป็น http (ไม่ใช่ localhost) → cookie `Secure` จะไม่ถูกส่ง = login ไม่ได้
- `SameSite=Lax` ไม่กระทบ Keycloak login (redirect กลับมาเป็น GET) และเว็บใน `*.audit.go.th` ถือเป็น same-site กันหมด

## วิธีทดสอบ (ถ้าแก้)
- unit test: header `Set-Cookie` ที่ได้ ต้องมี name/value/Max-Age เหมือนเดิม + `Secure; HttpOnly; SameSite=Lax`
- รัน gis บนเครื่องต่อ UAT (http://localhost — browser ยอม Secure บน localhost): login → ใช้งานแผนที่ → logout ต้องหลุดจริง
- ลอง Firefox + Chrome
