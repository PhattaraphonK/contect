# สถาปัตยกรรมและการทำงานของระบบ DIP Web Search (Frontend & API)

> **เอกสารวิเคราะห์และสรุปภาพรวมทางเทคนิค (System Architecture & Technology Stack)**
> **แหล่งข้อมูลต้นฉบับ:**
> - Backend: `C:\Users\DaySz\Desktop\Betime\dip-web-search-api`
> - Frontend: `C:\Users\DaySz\Desktop\Betime\dip-web-search`

---

## 1. บทนำและภาพรวมระบบ (System Overview)

ระบบ **DIP Web Search** (ระบบสืบค้นข้อมูลทรัพย์สินทางปัญญา กรมทรัพย์สินทางปัญญา / Department of Intellectual Property) เป็นพอร์ทัลสาธารณะสำหรับการค้นหา ตรวจสอบ และติดตามสถานะทรัพย์สินทางปัญญาทุกประเภทในประเทศไทย รองรับการสืบค้นข้อมูลครอบคลุม 8 หมวดหมู่หลัก และระบบค้นหารวม (Universal Search) โดยเชื่อมโยงฐานข้อมูลขนาดใหญ่เข้ากับระบบค้นหาความเร็วสูง (Elasticsearch) และฐานข้อมูลจัดการสถานะ (SQL Server + Redis)

ระบบแบ่งออกเป็น 2 ส่วนหลักที่ทำงานร่วมกัน:
1. **Frontend (`dip-web-search` หรือ `dip-web`)**: แอปพลิเคชันเว็บแบบ Single Page Application (SPA) พัฒนาด้วย **Vue 3.5**, **TypeScript** และ **Vite 7** มุ่งเน้นความรวดเร็วในการเรนเดอร์ การแสดงผลแบบ Responsive รองรับ Accessibility และระบบสร้างเงื่อนไขการค้นหาขั้นสูงแบบ Interactive Tree (AST)
2. **Backend API (`dip-web-search-api` หรือ `dip_api`)**: RESTful Web API พัฒนาด้วย **.NET 10** (C#) ทำหน้าที่เป็น Gateway จัดการความปลอดภัย, ตรวจสอบสิทธิ์ผู้ใช้ (Authentication & Authorization ผ่าน ThaiD), ควบคุมการค้นหาและแมปฟิลด์ไปยัง Elasticsearch, ทำ Caching ผ่าน Redis, เชื่อมต่อฐานข้อมูลประวัติและงานแอดมินบน SQL Server, และบันทึก Log การใช้งานระบบอย่างละเอียด

```
+-----------------------------------------------------------------------------------+
|                                  USER BROWSER                                     |
+-----------------------------------------------------------------------------------+
                                         │
                                         ▼ HTTPS
+-----------------------------------------------------------------------------------+
|                        Nginx Reverse Proxy & Static Host                          |
|  - เสิร์ฟ Vue SPA (dist)                                                          |
|  - ทำ TLS Termination & Rewrite เส้นทาง /auth?token=... -> /thaid-callback        |
|  - ส่งต่อ Headers: X-Real-IP, X-Forwarded-For, X-Forwarded-Proto                  |
+-----------------------------------------------------------------------------------+
             │                                              │
             ▼ / (Static Assets)                            ▼ /api/v4/* (API Proxy)
+-------------------------+             +-------------------------------------------+
|    Frontend (Vue 3)     |             |         Backend API (.NET 10)             |
| - Vue 3.5 + Vite 7      |             | - Controllers (v4), Health, Static Files  |
| - Pinia State           |             | - BaseSearchServiceV4 (Query Mapping)     |
| - Tailwind CSS 4        |             | - DynamicRoleClaimsTransformation         |
| - Lucene Tree Builder   |             | - RateLimiter & Security Headers          |
+-------------------------+             +-------------------------------------------+
                                                              │
            ┌───────────────────┬───────────────────┬─────────┴─────────┬──────────────────┐
            ▼                   ▼                   ▼                   ▼                  ▼
   +-----------------+ +-----------------+ +-----------------+ +-----------------+ +-----------------+
   |  Elasticsearch  | |  Elasticsearch  | |   SQL Server    | |      Redis      | |   Huawei OBS    |
   | (Search Server) | |  (Log Server)   | |  (DIP_FRAGILE/  | |  (Key Prefix    | | (Cloud Storage) |
   | ดัชนีข้อมูล 8   | | บันทึก Log 8    | |  PATENTSYSTEM)  | |   dip:*)        | | ไฟล์แนบ & ภาพ   |
   | หมวดทรัพย์สินฯ  | | รูปแบบสตรีม     | | ตาราง AIM_*     | | แคชผลค้นหา/สถิติ| | สิทธิบัตร       |
   +-----------------+ +-----------------+ +-----------------+ +-----------------+ +-----------------+
```

---

## 2. เทคโนโลยีและเครื่องมือที่ใช้ (Technology Stack)

### 2.1 ส่วนหน้า (Frontend: `dip-web-search`)

| ประเภท / หมวดหมู่ | เทคโนโลยี / ไลบรารี | เวอร์ชัน | หน้าที่และความสำคัญ |
|---|---|---|---|
| **Core Framework** | **Vue.js** | `^3.5.26` | เฟรมเวิร์กหลักแบบ Progressive ใช้ Composition API (`<script setup lang="ts">`) |
| **Language** | **TypeScript** | `~5.9.0` | การระบุ Type อย่างเข้มงวด ลดข้อผิดพลาดขณะเขียนโค้ด |
| **Build Tool / Bundler** | **Vite** | `^7.2.4` | ตัว Build และ Dev Server ที่มีความเร็วสูง รองรับ HMR (Hot Module Replacement) |
| **Vite Plugins** | `@vitejs/plugin-vue`, `@vitejs/plugin-vue-jsx`, `@vitejs/plugin-basic-ssl`, `vite-svg-loader` | ล่าสุด | คอมไพล์ไฟล์ `.vue`, จัดการ JSX, รองรับ HTTPS โหมด Dev, โหลดไฟล์ SVG เป็น Vue Component |
| **State Management** | **Pinia** | `^3.0.4` | จัดการ Global State เช่น การเข้าสู่ระบบ (`auth`), สถานะค้นหา (`searchState`), แบนเนอร์, ป็อปอัป |
| **Routing** | **Vue Router** | `^4.6.3` | ควบคุมเส้นทาง SPA, จัดการ Navigation Guards และรองรับการแบ่งหน้าย่อยตามแต่ละ Domain |
| **Styling & Design** | **Tailwind CSS** | `^4.1.18` | Utility-first CSS เฟรมเวิร์กเวอร์ชัน 4 ทำงานร่วมกับ `@tailwindcss/vite` |
| **UI Alerts & Modals** | **SweetAlert2** | `^11.26.24` | กล่องแจ้งเตือน (Modal Alert/Confirm) ที่ทันสมัย ทดแทน Alert พื้นฐานของเบราว์เซอร์ |
| **Data Visualization** | **Chart.js** & **vue-chartjs** | `^4.5.1` / `^5.3.3` | วาดกราฟแสดงข้อมูลสถิติบนหน้าเว็บ |
| **Image & Media** | **Cropper.js** & **vue-cropper** | `^2.1.0` / `^0.6.5` | ตัด/ปรับแต่งรูปภาพก่อนอัปโหลดเข้าระบบ |
| **DOM to Image** | **html-to-image** | `^1.11.13` | แปลง DOM Element เป็นไฟล์รูปภาพ (สำหรับ Export หรือ Snapshot) |
| **Spreadsheet Export** | **ExcelJS** | `^4.4.0` | สร้างและดาวน์โหลดไฟล์ Microsoft Excel (.xlsx) สำหรับผลการค้นหา |
| **Security Sanitizer** | **DOMPurify** | `^3.4.12` | คลีนแท็ก HTML ป้องกันช่องโหว่ Cross-Site Scripting (XSS) ในผลการค้นหา |
| **Unit Testing** | **Vitest** + `@vue/test-utils` | `^4.0.14` / `^2.4.6` | รันชุดทดสอบ Unit/Component Test (รวม 1,591 เทสต์ ใน 149 ไฟล์) |
| **End-to-End Testing** | **Playwright** | `^1.57.0` | รันชุดทดสอบ E2E อัตโนมัติ (Mocked backend ~1,093 เทสต์ + Live environment ~200 เทสต์) |
| **Code Quality** | **Oxlint**, **ESLint**, **Prettier**, **Husky** | ล่าสุด | ตรวจสอบคุณภาพโค้ดระดับ Rust-speed (`oxlint`), ฟอร์แมตโค้ด, ตรวจสอบก่อน Git Commit |

### 2.2 ส่วนหลัง (Backend: `dip-web-search-api`)

| ประเภท / หมวดหมู่ | เทคโนโลยี / ไลบรารี | เวอร์ชัน | หน้าที่และความสำคัญ |
|---|---|---|---|
| **Runtime & Framework** | **.NET 10 (ASP.NET Core Web API)** | `net10.0` | เฟรมเวิร์กหลักประสิทธิภาพสูง รองรับ C# สมัยใหม่, Async/Await สมบูรณ์แบบ |
| **ORM & Data Access** | **Entity Framework Core** | `10.0.0` | ใช้งานร่วมกับ SQL Server (`Microsoft.EntityFrameworkCore.SqlServer`) จัดการตารางข้อมูล `AIM_*` |
| **Micro-ORM** | **Dapper** | `2.1.28` | รัน Raw SQL ประสิทธิภาพสูง สำหรับตรวจสอบสถานะคำขอ (`PATENTSYSTEM`) และการดึงข้อมูลสถิติ |
| **Search Engine** | **Elasticsearch** (REST Client) | `7.8` | ระบบค้นหาข้อมูลความเร็วสูง (Search Cluster แยกต่างหากจาก Log Server) |
| **In-Memory Cache** | **StackExchange.Redis** | `3.1.13` | จัดการ Redis Cache (แคชผลค้นหา 30 นาที, แคชเนื้อหาแบนเนอร์/ป็อปอัป, แคชบทบาทผู้ใช้, นับสถิติเข้าชม) |
| **Authentication** | **JWT Bearer** & **System.IdentityModel.Tokens.Jwt** | `10.0.0` / `8.2.0` | ถอดรหัสและตรวจสอบ Token ประจำตัวผู้ใช้ รองรับ Role-based Authorization |
| **API Documentation** | **Swashbuckle.AspNetCore** & **Microsoft.OpenApi** | `10.1.7` / `2.7.5` | สร้างเอกสาร Swagger / OpenAPI Interactive Documentation |
| **Cloud Object Storage** | **Huawei Cloud OBS SDK** | `3.0.3` | อัปโหลด/ดาวน์โหลดไฟล์ภาพและเอกสารสิทธิบัตรบน Huawei Cloud Object Storage Service |
| **Logging Framework** | **log4net** & **Custom EsLogSink** | `3.3.2` | บันทึก Log แอปพลิเคชัน และสตรีม Log ไปยัง Elasticsearch 8 Index |
| **Traffic Throttling** | **ASP.NET Core RateLimiter** | ในตัว | ควบคุมจำนวน Request ตาม Client IP (เช่น จำกัด Login 10 ครั้ง/นาที, ค้นหา 60 ครั้ง/นาที) |
| **Unit/Integration Test** | **MSTest / xUnit** (`dotnet test`) | .NET 10 | รันชุดทดสอบ Backend ผ่าน 775 เทสต์ |

---

## 3. โครงสร้างหมวดหมู่การค้นหา (Search Domains & Indices)

ระบบรองรับการค้นหาทรัพย์สินทางปัญญาทั้งหมด 8 หมวดหมู่หลัก และระบบค้นหารวม โดยมีรหัสประจำหมวดหมู่ (Domain Code) และดัชนีใน Elasticsearch ดังนี้:

| Domain Code | ชื่อหมวดหมู่ภาษาไทย | Elastic Index ต้นทาง | เส้นทางหน้าผลลัพธ์ (Frontend Route) |
|:---:|---|---|---|
| **`inv`** | สิทธิบัตรการประดิษฐ์ (Invention Patent) | `optimized_search_1_ept_1` | `/invention-patent/result` |
| **`utl`** | อนุสิทธิบัตร (Petty / Utility Patent) | `optimized_search_1_ept_3` | `/invention-patent/result` |
| **`dsg`** | สิทธิบัตรการออกแบบผลิตภัณฑ์ (Design Patent) | `optimized_search_1_ept_2` | `/design-patent/result` |
| **`cpr`** | ลิขสิทธิ์ (Copyright) | `optimized_search_2_cpr_1` | `/copyright/result` |
| **`gi`** | สิ่งบ่งชี้ทางภูมิศาสตร์ (Geographical Indication) | `optimized_search_4_geographical` | `/geographical-indication/result` |
| **`cir`** | แบบผังภูมิของวงจรรวม (Layout-Designs of Integrated Circuits) | `optimized_search_1_ept_4` | `/circuit-design/result` |
| **`bio`** | ข้อมูลความหลากหลายทางชีวภาพและภูมิปัญญาท้องถิ่น (Biodiversity) | `optimized_search_5_1` | `/biodiversity/result` |
| **`tm`** | เครื่องหมายการค้า (Trademark) | `optimized_search_3_tm` | ลิงก์ไปยังระบบค้นหาเครื่องหมายการค้าภายนอก / หน้าค้นหาเฉพาะ |
| **`all`** | ทั้งหมด (Universal Search) | รวมทุกดัชนีข้างต้น | `/search?tab=all` |

---

## 4. กลไกการทำงานของระบบสำคัญ (Core System Mechanics)

### 4.1 สถาปัตยกรรม API Contract และการค้นหา (Structured Search)

ระบบไม่ได้ให้ Frontend ส่งคำสั่ง Elasticsearch Query DSL โดยตรง เพื่อความปลอดภัยและลดภาระฝั่ง Client:

1. **Client Friendly Format**: Frontend ส่ง JSON ในรูปแบบที่เข้าใจง่าย เช่น:
   - `search_list`: รายการเงื่อนไข เช่น `[{ "search_field": "owner_name", "search_condition": "*q*", "search_value": "บริษัท", "search_operator": "AND" }]`
   - `term_filters`: ตัวกรอง Facet จากแถบด้านข้าง (Sidebar) เช่น `{ "CONTRACT_TYPE": ["ศิลปกรรม"] }`
   - `sort_list`: ฟิลด์และลำดับการจัดเรียง
   - `page_number`, `size`, `from`: ข้อมูลการแบ่งหน้า
   - `raw_query` & `raw_query_string`: กรณีค้นหาขั้นสูง (Advanced Search) โดยรองรับไวยากรณ์ Lucene ที่ถูกจำกัดความยาว (ปลอดภัยจาก Injection)
2. **Controller Translation**: Backend คอนโทรลเลอร์ (สืบทอดจาก `StructuredSearchControllerBase` และเรียกใช้ `BaseSearchServiceV4`) จะทำการแมปชื่อฟิลด์ที่เป็นมิตร (Friendly Keys) ไปเป็นฟิลด์จริงใน Elasticsearch
3. **`_source` Allowlist Optimization**: Controller มีการระบุรายการฟิลด์ที่อนุญาตส่งกลับอย่างชัดเจน ข้อมูลส่วนเกินที่ UI ไม่ได้ใช้จะถูกตัดทิ้งจาก Elasticsearch ทันที ช่วยลดขนาด Payload ลงได้อย่างมหาศาล (เช่น เครื่องหมายการค้า ขนาดข้อมูลลดลงถึง **94%** จาก 5,557 ไบต์ เหลือ 327 ไบต์ต่อรายการ)
4. **Server-Owned Facets**: รายการ Facet ตัวกรองบน Sidebar ถูกกำหนดจาก Server ผ่าน `FacetSpec[]` เพื่อไม่ให้ฝั่ง Client ต้องรู้โครงสร้างภายในของ Elasticsearch
5. **Redis Result Caching**: มีแอตทริบิวต์ `[CacheSearchResult]` ครอบ Endpoint การค้นหา ผลลัพธ์ที่มีเงื่อนไขเดียวกันจะถูกแคชใน Redis เป็นเวลา 30 นาที (`1800s`) หาก Redis ไม่พร้อมใช้งาน ระบบจะข้ามไปดึงจาก Elasticsearch โดยตรงโดยไม่ทำให้ Request ล้มเหลว (Graceful Degradation)

---

### 4.2 ระบบค้นหาขั้นสูงแบบ Interactive Tree (AST Search Builder)

ฝั่ง Frontend มีระบบการสร้างเงื่อนไขการค้นหาขั้นสูงที่ออกแบบในลักษณะ **Abstract Syntax Tree (AST)**:
- **โครงสร้างข้อมูล (`AdvGroupNode`)**: ประกอบด้วยเงื่อนไขย่อย (`conditions`) และกลุ่มเงื่อนไขซ้อน (`subGroups`)
- **ตรรกะเชื่อมโยง**: รองรับตัวดำเนินการ **"และ" (AND)**, **"หรือ" (OR)**, และ **"ไม่เอา" (NOT)** ทั้งภายในกลุ่มเดียวกันและระหว่างกลุ่ม
- **State Persistence**: เก็บสถานะ Tree ไว้ใน Pinia Store (`useSearchStateStore`) แบบแยกตามแต่ละ Domain ทำให้ผู้ใช้สามารถกดย้อนกลับ (Back) และกลับมาแก้ไขเงื่อนไขเดิมได้โดยฟอร์มไม่หาย
- **การคอมไพล์เป็น Query**: คอมโพสิเบิล `useAdvancedQueryBuilder.ts` จะแปลงโครงสร้าง Tree นี้ออกมาเป็นประโยคคำสั่ง Lucene String ส่งไปให้ Backend ประมวลผล

---

### 4.3 ระบบบันทึก Log การค้นหา 2 ท่อแยกจากกัน (The Two Search Logs)

ระบบมีกลไกบันทึก Log การค้นหา 2 ท่อที่ทำงานแยกจากกันโดยสิ้นเชิง:

```
+-----------------------------------------------------------------------------------+
|               PIPELINE A: Elasticsearch Analytics Log (Dashboard)                 |
|  - วัตถุประสงค์: บันทึกปริมาณคำค้นหาเพื่อทำ Dashboard บน PowerBI                  |
|  - กลไก: Background ActionFilter ([LogSearch]) ทำงานแบบ Fire-and-forget          |
|  - ปลายทาง: Elasticsearch ดัชนี log_request_search_edw_logs                       |
|  - ข้อมูลที่เก็บ: เฉพาะคำค้น (Keyword) และชื่อหมวดหมู่ภาษาไทย (ไม่มีข้อมูลผู้ใช้)  |
|  - ตัวควบคุม: ควบคุมด้วย Header "X-Skip-Log: true"                                |
|    (ส่งเมื่อเป็นการเปลี่ยนหน้า (Pagination), เรียงลำดับ, Export หรือพรีวิวตัวกรอง) |
+-----------------------------------------------------------------------------------+

+-----------------------------------------------------------------------------------+
|               PIPELINE B: Saved Search / History (Reproducible Query)             |
|  - วัตถุประสงค์: บันทึกเงื่อนไขที่ผู้ใช้ต้องการเก็บไว้ เพื่อนำกลับมาค้นหาซ้ำ      |
|  - กลไก: ผู้ใช้กดปุ่ม "บันทึกเงื่อนไข" ด้วยตัวเอง (Explicit Click)                |
|  - ปลายทาง: ฐานข้อมูล SQL Server ตาราง AIM_SAVED_SEARCH                           |
|  - ข้อมูลที่เก็บ: Keyword, หมวดหมู่, ฟิลด์, เงื่อนไข URL Fragment (CONDITIONS)    |
|  - ความปลอดภัย: ต้องเข้าสู่ระบบผ่าน ThaiD ([Authorize])                           |
|  - การ Replay: นำเงื่อนไขมาสร้าง Query ใหม่ได้ผลลัพธ์เหมือนเดิม 100%             |
+-----------------------------------------------------------------------------------+
```

---

### 4.4 ระบบพิสูจน์ตัวตนผ่าน ThaiD Single Sign-On (ThaiD SSO Flow)

ระบบยกเลิกระบบล็อกอินด้วยรหัสผ่านแบบเดิม และใช้การยืนยันตัวตนผ่านแอปพลิเคชัน **ThaiD** ร่วมกับระบบกลางของกรมทรัพย์สินทางปัญญา (DIP Central):

1. ผู้ใช้คลิกปุ่มเข้าสู่ระบบ -> Frontend เปลี่ยนเส้นทางไปยังหน้า ThaiD Login ของ DIP Central
2. ผู้ใช้สแกน/ยืนยันตัวตนบนแอป ThaiD สำเร็จ -> DIP Central Redirect กลับมายัง Frontend ที่ `/thaid-callback?token=...`
3. Frontend ส่ง Token ไปที่ Backend Endpoint `POST /api/v4/auth/session-thaid`
4. Backend ยิงเรียก `/api/oauth/external/userinfo` ของ DIP Central เพื่อรับเลขบัตรประชาชน 13 หลัก (`citizen_id`) และชื่อผู้ใช้
5. Backend บันทึกหรืออัปเดตข้อมูลผู้ใช้ลงในตาราง `AIM_USER` ใน SQL Server
6. ตรวจสอบสิทธิ์ Admin ผ่านตารางเชื่อมโยง `AIM_USER_ROLE`
7. Backend ออก Local JWT Token (ระบุ Claim: `sub`, `citizen_id`, `role`) ส่งกลับให้ Frontend
8. ระบบใช้ `DynamicRoleClaimsTransformation` เพื่อตรวจสอบและอัปเดตสิทธิ์ Admin แบบเรียลไทม์จากแคช Redis ในทุก Request ที่มีการแนบ Token

---

### 4.5 ระบบตรวจสอบสถานะคำขอสิทธิบัตร (Patent Application Status)

สำหรับสิทธิบัตรการประดิษฐ์, อนุสิทธิบัตร และการออกแบบผลิตภัณฑ์:
- ระบบเชื่อมต่อกับฐานข้อมูล `PATENTSYSTEM` เพื่ออ่าน View: `V_CHECKSTATUS_MAIN` ผสานกับ `V_CHECKSTATUS_DETAIL`
- แสดงลำดับขั้นตอนทางทะเบียนอย่างแม่นยำ เช่น วันที่รับคำขอ, การประกาศโฆษณา, การชำระค่าธรรมเนียม
- ฝั่ง Frontend จะแสดงผลตามลำดับที่ส่งมาจากฐานข้อมูลโดยตรง โดยไม่มีการจัดเรียงใหม่ เพื่อให้ตรงกับเอกสารทะเบียนของกรมฯ

---

### 4.6 ระบบหลังบ้านสำหรับผู้ดูแลระบบ (Admin Management Portal)

ผู้ใช้ที่มีสิทธิ์ระดับ `admin` สามารถเข้าถึงฟังก์ชันจัดการระบบ ได้แก่:
1. **การจัดการแบนเนอร์ประชาสัมพันธ์ (Banner Management)**:
   - ตาราง `AIM_BANNER` และ `AIM_BANNER_SETTING`
   - จัดการภาพสไลด์, ลิงก์ปลายทาง, กำหนดช่วงเวลาแสดงผล (Start/End Date) และลำดับการแสดงผล (`SORT_ORDER`)
   - ระบบแคชจะถูกล้าง (Invalidate) ทันทีเมื่อมีการแก้ไข
2. **การจัดการหน้าต่างแจ้งเตือน (Popup Management)**:
   - ตาราง `AIM_POPUP` และ `AIM_POPUP_SETTING`
   - กำหนดภาพ Popup, ขนาด, ตำแหน่ง, และการหน่วงเวลาปิดอัตโนมัติ
3. **การจัดการสิทธิ์ผู้ดูแลระบบ (Admin Role Assignment)**:
   - กำหนดหรือเพิกถอนสิทธิ์ Admin โดยใช้เลขบัตรประจำตัวประชาชน 13 หลัก
4. **ระบบรับข้อเสนอแนะและแจ้งปัญหา (User Feedback)**:
   - ตาราง `AIM_FEEDBACK_PROBLEM` และ `AIM_FEEDBACK_ATTACHMENT`
   - บันทึกปัญหาการใช้งานพร้อมไฟล์ภาพแนบที่เก็บไว้บน Huawei Cloud OBS
5. **สถิติผู้เข้าใช้งาน (Web Visit Tracking)**:
   - นับจำนวนครั้งการเข้าชมผ่าน Redis Counter (`POST /api/v4/stats/visit`) ช่วยลดภาระการเขียนลงฐานข้อมูลหลัก

---

## 5. สถาปัตยกรรมฐานข้อมูลและสตรีม Log (Data Storage & Logging)

### 5.1 ตารางในฐานข้อมูล SQL Server (`dbo.AIM_*`)
ทุกตารางในฐานข้อมูลใช้ Collation `Thai_CI_AS` เพื่อให้การค้นหา เปรียบเทียบ และจัดเรียงภาษาไทยถูกต้องสมบูรณ์:

- **`AIM_USER`**: ข้อมูลบัญชีผู้ใช้งาน (อ้างอิงจากเลขบัตรประชาชน 13 หลัก)
- **`AIM_ROLE`**: ข้อมูลบทบาทในระบบ (`user`, `admin`)
- **`AIM_USER_ROLE`**: ตารางเชื่อมโยงการกำหนดสิทธิ์ผู้ใช้กับบทบาท
- **`AIM_SAVED_SEARCH`**: ประวัติเงื่อนไขการค้นหาที่ผู้ใช้บันทึกไว้
- **`AIM_LOG`**: บันทึก Log การทำงานทั่วไปของระบบ
- **`AIM_BANNER` & `AIM_BANNER_SETTING`**: ข้อมูลแบนเนอร์และการตั้งค่าระยะเวลาเลื่อนสไลด์
- **`AIM_POPUP` & `AIM_POPUP_SETTING`**: ข้อมูลป็อปอัปและการตั้งค่าการแสดงผล
- **`AIM_FEEDBACK_PROBLEM` & `AIM_FEEDBACK_ATTACHMENT`**: รายการแจ้งปัญหาและข้อมูลไฟล์แนบ
- **`AIM_SATISFACTION_SURVEY`**: ข้อมูลแบบประเมินความพึงพอใจการใช้งานระบบ

### 5.2 สตรีม Log บน Elasticsearch (8 Log Streams)
ระบบมี Sink กลาง (`EsLogSink`) คอยส่งข้อมูลไปยัง Elasticsearch Log Server (Port 9200):

1. **`SearchLog`** (`log_request_search_edw_logs`): สถิติการค้นหาสำหรับ Dashboard
2. **`AccessibilityLog`** (`log_accessibility`): สถิติการปรับฟอนต์/โหมดสี High Contrast เพื่อวัดการเข้าถึงของผู้พิการ
3. **`LoginLog`** (`log_login`): ประวัติการเข้าสู่ระบบผ่าน ThaiD
4. **`ErrorLog`** (`log_error`): รายละเอียด Exception และข้อผิดพลาดระดับ Server
5. **`CacheLog`** (`log_cache`): อัตรา Hit/Miss และสถานะ Unavailable ของ Redis
6. **`OutboundLog`** (`log_outbound`): การเชื่อมต่อไปยัง Service ภายนอก (เช่น DIP Central, OBS)
7. **`AccessDeniedLog`** (`log_access_denied`): บันทึกเมื่อเกิด 401 หรือ 403 (พยายามเข้าถึงหน้า Admin โดยไม่มีสิทธิ์)
8. **`AdminActionLog`** (`log_admin_action`): บันทึก Audit Trail ทุกครั้งที่แอดมินแก้ไขข้อมูลในระบบ

---

## 6. ความมั่นคงปลอดภัยและประสิทธิภาพ (Security & Performance)

1. **การควบคุมการเรียกใช้งาน (Rate Limiting)**:
   - ใช้ `Microsoft.AspNetCore.RateLimiting` แบบ Fixed Window Partition ตาม Client IP
   - กำหนดโควตาการเรียกใช้งาน: Global (300 req/min), ค้นหา (60 req/min), ล็อกอิน (10 req/min), ส่ง Feedback (5 req/min)
2. **ความปลอดภัยของ HTTP Headers**:
   - บังคับใช้ CSP (`Content-Security-Policy`), HSTS (`Strict-Transport-Security`), `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`
   - กำหนด `Cache-Control: no-store` บนข้อมูลอ่อนไหว
3. **การจัดการ Client IP ผ่าน Reverse Proxy**:
   - มีการตั้งค่า `ForwardedHeadersOptions` เพื่อดึง IP ที่แท้จริงจาก `X-Forwarded-For` มาใช้งานในระบบ Rate Limit และ Logging ได้ถูกต้อง ไม่ถูกบดบังด้วย IP ของ Nginx
4. **Graceful Degradation ในการเชื่อมต่อ**:
   - **Redis**: ตัวเชื่อมต่อทำงานแบบ `Lazy<IConnectionMultiplexer>` พร้อม `AbortOnConnectFail = false` หาก Redis ดับ แอปพลิเคชันจะไม่ล่ม แต่จะสลับไปดึงข้อมูลตรงจากฐานข้อมูลหลักแทน
   - **EpatentConnection**: หากการเชื่อมต่อไปยังฐานข้อมูลสถานะคำขอมีปัญหา หน้าจอจะแสดงข้อความแจ้งเตือนอย่างสุภาพแทนที่จะแสดง Error 500

---

## 7. คู่มือการทดสอบและการติดตั้ง (Deployment & Testing)

### คำสั่งสำหรับ Frontend (`dip-web-search`)
```bash
# ติดตั้ง Dependencies
npm install

# รัน Development Server
npm run dev

# ตรวจสอบ Type ด้วย vue-tsc และ Build สำหรับ Production
npm run build

# ตรวจสอบโค้ดด้วย Linter (Oxlint + ESLint)
npm run lint

# รัน Unit Tests (Vitest)
npx vitest run

# รัน End-to-End Tests (Playwright)
npm run test:e2e          # แบบ Mocked backend
npm run test:e2e:live     # ทดสอบกับ API จริง
```

### คำสั่งสำหรับ Backend (`dip-web-search-api`)
```bash
# Build และรันชุดทดสอบทั้งหมด
dotnet build
dotnet test

# Deploy ไปยังเครื่องเซิร์ฟเวอร์ Development (192.168.10.43)
./deploy-dev.sh

# Build Docker Image และ Push ขึ้น Huawei Cloud SWR สำหรับ UAT
./deploy-uat.sh 1
```

---

## 8. สรุปจุดสำคัญที่ต้องระมัดระวัง (Key Gotchas & Constraints)

1. **ความหมายของโฟลเดอร์ `services/api/v5/` ใน Frontend**:
   - เป็นเพียง **ชื่อโมดูล** เท่านั้น ไม่ใช่เวอร์ชันของ API ตัวแปร `V5_BASE_URL` ถูกกำหนดให้ชี้ไปที่ `/api/v4` เสมอ (ไม่มี Controller v5 บน Backend)
2. **ค่าเริ่มต้นของ `X-Skip-Log`**:
   - ต้องคงค่าเริ่มต้นเป็น `false` เพื่อให้การค้นหาปกติถูกบันทึกลงในสถิติการใช้งาน และส่ง `true` เฉพาะในกรณี Pagination, Export หรือ Preflight เท่านั้น
3. **Collation ของฐานข้อมูล SQL Server**:
   - คอลัมน์ข้อความทั้งหมดในตาราง `AIM_*` ต้องใช้ `COLLATE Thai_CI_AS` เสมอ เพื่อป้องกันข้อผิดพลาดในการค้นหาและจัดเรียงตัวอักษรภาษาไทย
4. **การเพิ่ม Sidebar Facet ใหม่**:
   - ต้องเพิ่มทั้งในไฟล์คอนฟิกฝั่งเว็บ (`*SearchConfig.json`) และประกาศ `FacetSpec` บน Controller ฝั่ง API ให้มีค่า `Key` ตรงกัน จึงจะแสดงผล Checkbox บนหน้าจอได้ถูกต้อง
