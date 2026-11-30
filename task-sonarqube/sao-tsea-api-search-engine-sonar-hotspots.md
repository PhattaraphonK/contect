# sao-tsea-api-search-engine — Security Hotspots (จดไว้ก่อน ยังไม่ review)

- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-tsea-api-search-engine`
- **ที่มา:** เจ้าของวางจากหน้า Sonar (2026-11-27) · สั่ง "จดไว้ก่อน" → **ยังไม่แก้ / ยังไม่กด review ใน Sonar**

## สถานะ

| # | ไฟล์ | Hotspot | Rule | สถานะ |
|---|---|---|---|---|
| 1 | `spring/SecurityConfig.java` L31 | Make sure disabling Spring Security's CSRF protection is safe here. (High) | java:S4502 | ✅ ตรวจแล้ว → Safe (รอกดใน Sonar) |
| 2 | `web/service/SearchService.java` `expandSearchText` | regex `\s*\|\s*` ใน `replaceAll` ช้าแบบ polynomial (Medium) | java:S5852 | ✅ **แก้แล้ว** (2026-11-27) · ยังไม่ commit |
| 3 | `web/service/SearchService.java` `isKeyValuePair` | regex `.+\s*:\s*.+` ช้าแบบ polynomial (Medium) | java:S5852 | ✅ ตรวจแล้ว → Safe (วัดแล้ว) หรือเขียนใหม่ก็ได้ |
| 4 | `spring/SecurityConfig.java` `corsConfigurationSource` | CORS `allowedOrigins("*")` (Low) | java:S5122 | ✅ ตรวจแล้ว → Safe (รอกดใน Sonar) |

**วัดเวลาจริง (JDK 17, 2026-11-27)** — input ยาว n ตัวอักษร:

| n | #2 `replaceAll("\\s*\\|\\s*")` กับช่องว่าง n ตัวไม่มี `\|` | #3 `matches(".+\\s*:\\s*.+")` |
|---|---|---|
| 1,000 | 7 ms | 1 ms |
| 10,000 | 273 ms | 1 ms |
| 20,000 | 1,185 ms | 3 ms |
| 40,000 | **4,053 ms** | 1 ms |

## 1. ปิด CSRF ใน `SecurityConfig.filterChain` (L31)

```java
http.csrf(AbstractHttpConfigurer::disable)
    .cors(cors -> cors.configurationSource(corsConfigurationSource()))
    .authorizeHttpRequests(... "/v1/**" hasAuthority("SCOPE_openid") ... anyRequest().authenticated())
    .oauth2ResourceServer(o -> o.jwt(jwt -> jwt.decoder(jwtDecoder(...))));
```

**ข้อมูลจากโค้ด (ตรวจ 2026-11-27) สำหรับใช้ตัดสินตอน review:**
- API เป็น OAuth2 resource server ยืนยันตัวตนด้วย JWT ใน header `Authorization: Bearer ...` เท่านั้น
- ไม่มี `formLogin`, `httpBasic`, `oauth2Login` · ไม่มีโค้ดใช้ `Cookie` / `HttpSession` / `JSESSIONID` ใน `src/main`
- CORS ตั้ง `allowedOrigins/Methods/Headers = *` และ **ไม่ได้เปิด `allowCredentials`** → browser ไม่ส่ง cookie ข้ามโดเมนมาอยู่แล้ว
- CSRF อาศัยการที่ browser แนบ cookie/session ให้เองอัตโนมัติ · token แบบ Bearer ต้องให้ JS ใส่เองทุก request → เว็บอื่นปลอม request แทนผู้ใช้ไม่ได้

**ความเห็นเบื้องต้น:** ปิด CSRF ได้อย่างปลอดภัยสำหรับ API แบบนี้ → ตอน review น่าจะกด **Safe** ใน Sonar พร้อมเหตุผลข้างบน โดยไม่ต้องแก้โค้ด
- ถ้าอยากให้ชัดในโค้ด (ไม่บังคับ): เพิ่ม `sessionManagement(s -> s.sessionCreationPolicy(STATELESS))` + comment อธิบายว่าทำไมปิด CSRF

**✅ ตรวจหน้าเว็บแล้ว (2026-11-27) `sao-tsea-web-search-engine`:**
- ใช้ `KeycloakAngularModule` (keycloak-angular 16) · `keycloak.init(...)` ใน `app-routing.module.ts` ไม่ได้ปิด bearer interceptor → แนบ `Authorization: Bearer <token>` ให้ทุก request ของ HttpClient (ยกเว้น GET `/assets`, `/clients/public` ตาม `shouldAddToken`)
- ไม่มี `withCredentials` ในโค้ดหน้าเว็บ → ไม่ส่ง cookie ไป API
- **สรุป:** ยืนยันได้ว่าเป็น Bearer token ทาง header ล้วน → กด **Safe** ใน Sonar ได้ (ยังไม่ได้กด รอเจ้าของ)
- **ข้อความที่ใช้ตอนกด Safe:** "Stateless REST API authenticated only by OAuth2 JWT Bearer tokens in the Authorization header (Keycloak). No session or cookie authentication, CORS does not allow credentials, so CSRF does not apply."

## 2. `expandSearchText`: `searchText.replaceAll("\\s*\\|\\s*", " OR ")` — ⚠ ควรแก้

- **ทำไมช้า:** ถ้าข้อความมีช่องว่างยาว ๆ แต่ไม่มี `|` regex จะเริ่มลองจากทุกตำแหน่งในช่องว่าง แต่ละครั้งกินช่องว่างจนสุดแล้วล้มกลับ → เวลาโต n² (40,000 ช่องว่าง = 4 วินาที CPU ต่อ request, 200,000 ≈ 100 วินาที)
- **ใครยิงได้:** ผู้ใช้ที่ login แล้ว (ต้องมี JWT) ส่ง `q` ยาว ๆ ไป `/v1/search/es` หรือ `/v1/search/suggestions` · API ไม่ได้จำกัดความยาว `q` · ยิงซ้ำหลายครั้งพร้อมกันกิน CPU จนเว็บช้าทั้งระบบได้
- **ทางแก้ที่เสนอ (ผลเหมือนเดิมทุกตัวอักษร):** เขียนแทนด้วย loop ที่วิ่งรอบเดียว (linear) — เจอ `|` แล้วตัดช่องว่างก่อนหน้า (เฉพาะที่มาจาก input) + ข้ามช่องว่างหลัง แล้วใส่ " OR "
  - `\s` ของ Java (ไม่เปิด UNICODE) = space, `\t`, `\n`, `\x0B`, `\f`, `\r` → ต้องใช้ชุดนี้ให้ตรง ไม่ใช่ `Character.isWhitespace`
  - ทดสอบ: สุ่ม input หลายหมื่นแบบเทียบกับ `replaceAll` เดิมต้องตรงทุกตัว + golden `expandSearchText` / `tokenizeSearchText`
- **ทางเสริม (ไม่บังคับ):** จำกัดความยาว `q` — แต่เปลี่ยนพฤติกรรมกับคำค้นยาวมาก จึงไม่ใช่ทางแรก

**✅ แก้แล้ว (2026-11-27, ยังไม่ commit · `SearchService` +29/−1):**
- `searchText.replaceAll(...)` → `pipesToOr(searchText)` (loop รอบเดียว) + `isRegexWhitespace` (ชุดเดียวกับ `\s` ของ Java)
- **เทียบกับ `replaceAll` เดิม:** สุ่ม 300,000 ข้อความ (ช่องว่างทุกชนิด, `|` ติดกัน, ไทย, ` `, ` `, `　` ที่ `\s` ไม่นับ) + 15 กรณีกำหนดเอง → **ตรงทุกตัว 300,015/300,015**
- **เวลา:** ช่องว่าง 40,000 ตัว 4,053 ms → **3 ms** · 1,000,000 ตัว → 69 ms
- **golden ทุกชุดตรง** (`expandSearchText`, `tokenizeSearchText`, `searchFromES`, controller ฯลฯ) · เทสต์ทั้งชุด 198/198 ผ่าน

## 3. `isKeyValuePair`: `token.matches(".+\\s*:\\s*.+")` — Safe

- token ที่ส่งเข้ามาได้มาจาก `tokenizeSearchText` (`[^\s()]+`) → **ไม่มีช่องว่างเลย** `\s*` จึงจับว่างเสมอ เหลือเป็น `.+:.+` ซึ่งเป็น linear · วัดแล้ว 40,000 ตัวอักษร = 1 ms
- **ทางเลือก:**
  - กด **Safe**: "Only called with tokens produced by tokenizeSearchText ([^\s()]+), which never contain whitespace, so the pattern reduces to .+:.+ and runs in linear time (measured 1 ms for 40k chars)."
  - หรือเขียนใหม่ไม่ใช้ regex: มี `:` ที่ไม่ใช่ตัวแรกและตัวสุดท้าย (`int i = token.indexOf(':', 1); return i >= 1 && i <= token.length() - 2;`) — ผลเท่าเดิมสำหรับ token ที่ไม่มีช่องว่าง

## 4. CORS `allowedOrigins("*")` — Safe

- ไม่ได้เปิด `allowCredentials` (บรรทัดนั้น comment ไว้) → browser ไม่ส่ง cookie / credential ข้ามโดเมน
- ทุก endpoint `/v1/**` ต้องมี Bearer JWT (`SCOPE_openid`) · เว็บอื่นที่เรียกข้ามโดเมนไม่มี token ของผู้ใช้ → เรียกได้แค่ได้ 401
- จำกัด origin ได้ แต่ต้องรู้ origin ทุกที่ที่เรียก API (หน้าเว็บ dev/uat/trial/prod + ระบบที่ฝัง search แบบ embed) ถ้าตกหล่นจะใช้งานไม่ได้ → เสี่ยงกว่าประโยชน์
- **ข้อความที่ใช้ตอนกด Safe:** "Any origin may call the API, but credentials are not allowed (allowCredentials is off) and every /v1/** endpoint requires an OAuth2 Bearer JWT, which a third-party site cannot obtain for the user. Cross-origin calls without the token get 401."
