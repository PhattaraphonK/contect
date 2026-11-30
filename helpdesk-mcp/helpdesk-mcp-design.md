# MCP-HELPDESK — ร่างออกแบบระบบ (ทำได้ก่อน Odoo พร้อม)

ร่างวันที่ 2026-11-16 · อ้างอิง [helpdesk-mcp-66-items.md](helpdesk-mcp-66-items.md) (ที่มาของข้อมูล 66 ข้อ) และ [helpdesk-odoo-request.md](helpdesk-odoo-request.md) (สิ่งที่ขอทีม Odoo)

> **สร้างแล้ว 2026-11-17** ที่ `Betime/MCP-HELPDESK` (.NET 10, 14 tools, ทดสอบกับ BT-Helpdesk production แล้ว · ยังไม่ deploy) — ดู `MCP-HELPDESK/README.md`, `TASKS.md`, `docs/HANDOFF.md`

## สรุป

- **ใช้ .NET 10 ได้** · .NET 10 เป็น LTS (support ถึง พ.ย. 2028) · C# MCP SDK ตัวทางการ (`ModelContextProtocol.AspNetCore`) เป็นเวอร์ชัน stable 2.4.0 และรองรับ Streamable HTTP แบบเดียวกับที่ MCP-PROJECT ใช้ · เครื่อง dev มี .NET SDK 10.0.402 แล้ว
- **ทำได้ก่อนโดยไม่ต้องรอ Odoo:** โครง MCP + auth, ข้อมูลโครงการและ SLA จาก TOR, SLA engine, ฐานข้อมูล Ticket กลาง และ tool KPI ทั้งหมดโดยทดสอบกับข้อมูลตัวอย่าง
- **ต้องรอ Odoo:** ตัวดึงข้อมูลจาก Odoo (adapter) ซึ่งเป็นชิ้นสุดท้ายที่เสียบเข้ามา
- **ต้องรอการตัดสินใจ:** เกณฑ์ Green/Yellow/Red, กติกา SLA บางข้อ และที่เก็บ Risk/Action (ดู Q ในไฟล์ 66 ข้อ)

## การตัดสินใจ 2026-11-17: Odoo เป็นแหล่งข้อมูลเดียว

(แทนการตัดสินใจก่อนหน้าในวันเดียวกัน ที่ให้ดึงจาก Today Task / Project Register และสร้าง API ใหม่ในสองระบบนั้น)

- MCP-HELPDESK **แยกจากระบบอื่น** และ**ดึงข้อมูลจาก BT-Helpdesk (Odoo) เท่านั้น** ไม่เรียก Today Task, Project Register หรือ HAOP
- ตามที่ทีมแจ้ง ข้อมูลโครงการ สัญญา PM และอื่นๆ **มีอยู่ใน Odoo แล้ว** ไม่ต้องจับคู่กับ Project Register และไม่ต้องสร้าง API ใหม่ในระบบอื่น
- ตอนนี้ API ของ Odoo มีแค่ 5 endpoint (`cases`, `cases/{id}`, `services`, `priorities`, `teams`) ข้อมูลที่มีใน Odoo แต่ API ยังไม่ส่งออกมา ต้องขอทีม Odoo เพิ่มใน `bt_helpdesk_api`

### ต้องยืนยันว่า Odoo มีและ API ส่งออกมาไหม

| ข้อ | ข้อมูล | น่าจะอยู่ที่ | สถานะ |
|---|---|---|---|
| 1–4 | ชื่อ/รหัสโครงการ, หน่วยงานลูกค้า, PM, On-site, วันเริ่ม/สิ้นสุดสัญญา | `/services` | ❓ รอดู response |
| 5, 7–13, 18–23, 25–29, 31, 35, 39 | ข้อมูล Case | `/cases`, `/cases/{id}` | 🟡 endpoint มีแล้ว รอดูฟิลด์ |
| 10, 11, 30, 63 | ประวัติสถานะ / ผู้รับผิดชอบ | `/cases/{id}` | ❓ ถ้าไม่มี ต้องเก็บ snapshot เอง |
| 14–17, 44, 61 | SLA ตามสัญญาของแต่ละโครงการ | `/priorities` (SLA ตาม priority) + `priority_late_flag` | ❓ SLA แยกตามโครงการหรือชุดเดียว |
| 45 | ค่าปรับ / งวดส่งมอบ | ? | ❓ |
| 32 | Workload | Case ต่อคน (ชั่วโมงทำงานจริงอยู่ใน Today Task ซึ่งไม่ใช้แล้ว) | 🟡 นับจาก Case |
| 33 | Preventive Maintenance | Case Type? | ❓ |
| 36–43 | Root cause, workaround, CSAT, ข้อร้องเรียน, Escalation | `/cases/{id}` | ❓ |
| 46–55 | งานนอก TOR, CR, ทรัพยากร, ความเสี่ยง, Action (Owner, Due date, สถานะ) | ? | ❓ ถ้า Odoo ไม่มี ข้อพวกนี้ยังไม่มีที่เก็บ |
| 56 | สิทธิ์รายโครงการ | ผู้ใช้/ทีมใน Odoo + Entra ID | ❓ |
| 57–60, 64–66 | filter, drill-down, กราฟ, export, Last Sync | MCP + Claude / Dashboard | — |

### Green / Yellow / Red (ข้อ 6, 62): ให้ Claude ประเมิน

- MCP **ไม่คำนวณสีเอง** แต่มี tool `get_project_health` ส่งข้อเท็จจริงรายโครงการ: SLA % (ตอบรับ / แก้ไข), จำนวนผิด SLA, Case ค้างที่เลยกำหนด, aging, Case ระดับ `U` / `I` ที่ค้าง, แนวโน้มเทียบเดือนก่อน, Case ที่ไม่มี priority
- แนบ **แนวทางการประเมิน** (rubric) เป็นข้อความใน MCP (MCP prompt หรือใน `get_data_contract`) เช่น "Red = มี Case ระดับ U ค้างเลยกำหนด หรือ SLA แก้ไข < 80%" · คนแก้ข้อความนี้ได้โดยไม่ต้องแก้โค้ด
- Claude ต้องบอก**สี + เหตุผล + ตัวเลขที่ใช้** ทุกครั้ง และระบุว่าเป็นการประเมินโดย AI
- ข้อควรระวัง: ถามซ้ำอาจได้สีต่างกันถ้าข้อมูลก้ำกึ่ง · rubric ช่วยให้คงที่ขึ้น · ถ้าวันหลังทำ Dashboard web ที่ต้องแสดงสีโดยไม่ผ่าน Claude ต้องแปลง rubric เป็นสูตร

**แนวทางการประเมิน v0** (ตกลงใช้เป็นจุดเริ่ม 2026-11-17 · ปรับได้ภายหลัง) · ประเมินรายโครงการ (Service) ในช่วงวันที่ที่ถาม

| สี | เงื่อนไข (ข้อใดข้อหนึ่ง) |
|---|---|
| 🔴 Red | มี Case เร่งด่วน (`tm` = `U` หรือ `I`) ที่ยังไม่ finish และเลยกำหนด SLA แล้ว · หรือ SLA แก้ไข < 80% |
| 🟡 Yellow | SLA แก้ไข 80–95% · หรือมี Case ค้าง (open / process) อายุเกิน 14 วัน · หรือ Case ค้างเพิ่มขึ้นจากเดือนก่อน |
| 🟢 Green | ไม่เข้าเงื่อนไข Red หรือ Yellow |
| ⚪ ประเมินไม่ได้ | Case ที่มี SLA ในช่วงนั้นน้อยกว่า 5 ใบ · หรือ Case เกินครึ่งไม่มี priority |

- SLA แก้ไข % = Case ที่ `priority_late_flag` = `N` ÷ (Case ที่เป็น `N` + `NF`) · รอทีม Odoo ยืนยันความหมาย `N` / `NF` และ `tm`
- Claude ต้องตอบเป็น: สี · เงื่อนไขที่ทำให้ได้สีนี้ · ตัวเลขที่ใช้ · "ประเมินโดย AI ตามแนวทาง v0"

### ผลที่ตามมา
- **ตัดออก:** reference client ไป Today Task / HAOP, API ใหม่ N1–N5 ในระบบอื่น, การจับคู่โครงการ
- **SLA engine:** ไม่ต้องทำ ถ้า Odoo มี SLA ตามสัญญาของแต่ละโครงการอยู่แล้ว · ต้องทำ ถ้า Odoo มีแค่ SLA ตาม priority ชุดเดียว แต่ข้อ 61 ต้องเทียบตามสัญญา
- **ขั้นต่อไป:** ดู response จริงของ `/services` และ `/cases/{id}` แล้วสรุปว่าข้อไหนมีครบ ข้อไหนต้องขอทีม Odoo เพิ่มใน API

เนื้อหาหัวข้อ 2–6 ด้านล่างเขียนก่อนการตัดสินใจนี้ ส่วนที่ขัดกันให้ยึดหัวข้อนี้

---

## 1. .NET 10 ได้ไหม

ได้ ข้อดีข้อเสียเทียบกับทำด้วย NestJS แบบ MCP-PROJECT:

| | .NET 10 | NestJS (แบบ MCP-PROJECT) |
|---|---|---|
| MCP SDK | `ModelContextProtocol` 2.4.0 (stable, ทางการ) | `@modelcontextprotocol/sdk` 1.29 |
| งาน sync เบื้องหลัง | มี `BackgroundService` ในตัว | ต้องเพิ่ม scheduler เอง |
| คำนวณ SLA / KPI | type ชัด, เร็ว, เขียน unit test ง่าย | ได้เหมือนกัน |
| ใช้โค้ดเดิมซ้ำ | ใช้ไม่ได้ ต้องเขียนใหม่: auth, `meta`, error format, HTTP client ไป Today Task/HAOP | copy จาก MCP-PROJECT ได้เลย |
| ทีมดูแล | ต้องมีคนดูแล 2 stack | stack เดียวกับของเดิม |

**ข้อควรระวัง**
1. **ต้องรักษา contract ให้เหมือน MCP-PROJECT:** `meta`, error `{ code, message, retryable }`, `canonicalEmployeeId`, change feed แบบ `since` / `nextCursor` / `eventId` เพื่อให้ Claude ใช้สอง MCP ร่วมกันได้ไม่สับสน
2. **MySQL กับ EF Core 10:** Pomelo (provider MySQL ที่นิยมที่สุด) เวอร์ชัน stable ล่าสุดคือ 9.0.0 ซึ่งรองรับถึง EF Core 9 (เช็คจาก NuGet 2026-11-16) จึงเสนอใช้ **Dapper + MySqlConnector** แทน EF Core (รายละเอียดหัวข้อ 3)
3. **เชื่อม Odoo ผ่าน REST API ที่ทีม Odoo ทำให้** (ดูหัวข้อ 2.1) ไม่ต้องเรียก JSON-RPC ของ Odoo เอง ใช้ `HttpClient` ธรรมดา

---

## 2. สถาปัตยกรรม

```
                         ┌───────────────────────── MCP-HELPDESK (.NET 10, 1 container) ─────────────────────────┐
                         │                                                                                        │
Claude ── /mcp ─────────▶│  MCP tools ──▶ KPI / Query service ──▶ Ticket store (MySQL: bt_helpdesk)              │
Dashboard ── /api ──────▶│  (phase 2)                                    ▲                                        │
                         │                                               │ upsert + event + snapshot              │
                         │  Sync worker (BackgroundService) ─────────────┘                                        │
                         │     ├─ IHelpdeskSource: SampleSource (ตอนนี้) → OdooSource (เมื่อได้ API user)          │
                         │     └─ SLA engine (คำนวณ deadline / breach ตอน sync)                                   │
                         │                                                                                        │
                         │  Reference data (cache) ◀── Today Task /api/integration                               │
                         │     projects, tor (SLA + ค่าปรับ), onsite-staff, milestones, holidays*                  │
                         │  Employee map ◀── HAOP /integration/v2 (canonicalEmployeeId)                          │
                         └────────────────────────────────────────────────────────────────────────────────────────┘
* holidays ยังไม่มี endpoint ใน Today Task ต้องเพิ่ม (หัวข้อ 6)
```

### 2.1 BT Helpdesk Read-only API (ได้จากทีม Odoo 2026-11-17)

- Odoo 12 · โมดูล `bt_helpdesk_api` · **production** `https://bt.dev.demotoday.net/` · db `bt-helpdesk` · Bearer token
- ที่มา: `context/helpdesk-mcp/BT Helpdesk Read-only API.postman_collection.json` (ไม่มีตัวอย่าง response และยังไม่ได้ token)

| Endpoint | Query | ใช้กับ |
|---|---|---|
| `GET /bt_helpdesk/api/v1/cases` | `db`, `status` (open,process,finish,closed,cancel คั่นด้วย comma), `service_code`, `date_from` / `date_to` (UTC), `updated_since` (UTC), `limit` 1–200, `offset` · ตอบ `{ items, total }` | sync แบบเฉพาะส่วนที่เปลี่ยนด้วย `updated_since` |
| `GET /bt_helpdesk/api/v1/cases/{id}` | `db` · มี `priority_late_flag` | รายละเอียด + ธงเกิน SLA |
| `GET /bt_helpdesk/api/v1/services` | `db` · Service + Sub service + `service_code` | จับคู่โครงการ, ระบบ/module (ข้อ 35) |
| `GET /bt_helpdesk/api/v1/priorities` | `db` · ระยะเวลา SLA ต่อ priority | severity + SLA ฝั่ง Odoo |
| `GET /bt_helpdesk/api/v1/teams` | `db` | กลุ่มผู้รับผิดชอบ (ข้อ 29) |

สิ่งที่กระทบการออกแบบ:
- **ไม่มี endpoint ประวัติ** ถ้า `cases/{id}` ไม่มีประวัติแนบมา ต้องเก็บ snapshot / event เอง จึงยังต้องมี Ticket store (ตอบเรื่อง "ต้องมี DB ไหม": น่าจะต้องมี แต่เล็ก) · ยืนยันได้เมื่อเห็น response จริง
- **SLA มี 2 แหล่ง:** Odoo (`priorities` + `priority_late_flag`) กับ TOR (ตามสัญญา) ต้องตัดสินใจว่าใช้ตัวไหนเป็นหลัก (Q6) · เสนอให้เก็บทั้งสองค่าและแสดงเทียบกันในช่วงแรก
- เวลาจาก API เป็น UTC ต้องแปลงเป็นเวลาไทยตอนแสดงผลและตอนคิดเวลาทำการ
- sync ทีละหน้าสูงสุด 200 รายการ · ครั้งแรกดึงทั้งหมดด้วย `offset` จากนั้นใช้ `updated_since`

หลักการ:
- **Ticket ทุกใบเข้า store กลางก่อน** ทั้ง MCP และ Dashboard อ่านจาก store ไม่มีใครเรียก Odoo สด เพื่อให้ตัวเลขตรงกัน มีข้อมูลย้อนหลัง และระบบยังใช้ได้ตอน Odoo ล่ม
- **SLA คำนวณครั้งเดียวตอน sync** แล้วเก็บผลไว้ ไม่คำนวณใหม่ทุกครั้งที่ถาม
- **ข้อมูลโครงการไม่ copy มาเป็นของเรา** อ่านจาก Today Task integration API (endpoint เดียวกับที่ MCP-PROJECT ใช้) แล้ว cache ไว้
- **อ่านอย่างเดียวต่อระบบต้นทาง** เหมือน MCP-PROJECT

---

## 3. Tech stack

| ส่วน | เลือก | เหตุผล |
|---|---|---|
| Runtime | .NET 10 (LTS) · ASP.NET Core Minimal API | |
| MCP | `ModelContextProtocol.AspNetCore` 2.4.0 · Streamable HTTP, stateless | แบบเดียวกับ MCP-PROJECT |
| ฐานข้อมูล | MySQL 8 · database ใหม่ `bt_helpdesk` | ทีมใช้ MySQL อยู่แล้ว (Today Task, Project Register) · ต้องตกลงว่าวางบน server ไหน |
| Data access | Dapper + MySqlConnector 3.0 | งานหลักเป็น query รายงาน (GROUP BY, aging, SLA %) เขียน SQL ตรงอ่านง่ายกว่า และไม่ติดเรื่อง Pomelo |
| Migration | DbUp (SQL script เรียงเลข) | ตรงกับแนวทาง `V1__...sql` ของ Today Task |
| Background sync | `BackgroundService` + `PeriodicTimer` | ไม่ต้องเพิ่ม library · ถ้าต้องตั้งเวลาซับซ้อนค่อยใช้ Quartz.NET |
| HTTP client | `HttpClientFactory` + `Microsoft.Extensions.Http.Resilience` | retry / timeout / circuit breaker ไป Today Task, HAOP, Odoo |
| Auth | `x-api-key` ก่อน → Microsoft Entra ID (JWT Bearer) เมื่อ App Registration พร้อม | เหมือนแผนของ MCP-PROJECT |
| Log | Serilog → JSON → Filebeat → Elasticsearch | ใช้ pipeline เดิม (MCP-PROJECT มี `filebeat.yml`) |
| Test | xUnit · Testcontainers (MySQL) สำหรับ integration test | |
| Deploy | Docker (`mcr.microsoft.com/dotnet/aspnet:10.0`) · Jenkins · join network `haop-deploy` · nginx path `/api/helpdesk/` | แบบเดียวกับ MCP-PROJECT |
| Code quality | SonarQube (`dotnet-sonarscanner`) | ทีมใช้ Sonar อยู่แล้ว |

ตรวจเวอร์ชันของ DbUp, Serilog, Testcontainers ตอนสร้าง project จริง

### โครง solution

```
BtHelpdesk.sln
src/
  BtHelpdesk.Core/            ไม่ขึ้นกับ DB หรือ HTTP
    Tickets/                  Ticket model กลาง, สถานะกลาง, severity กลาง
    Sla/                      SLA engine, BusinessCalendar, SlaRuleSet
    Kpi/                      สูตร KPI (SLA %, aging bucket, carried-over)
    Sources/IHelpdeskSource.cs
  BtHelpdesk.Infrastructure/
    Store/                    Dapper repositories + DbUp scripts
    Sources/Sample/           SampleSource (อ่าน JSON/CSV ตัวอย่าง)
    Sources/Odoo/             OdooSource (ทำทีหลัง)
    Reference/                TodayTaskClient (projects, tor, onsite, holidays), HaopClient (employee map)
  BtHelpdesk.Host/            ASP.NET Core: /mcp, /health, auth, Sync worker
    Mcp/Tools/                1 ไฟล์ต่อกลุ่ม tool
    Mcp/Contract/             meta, error, data contract
tests/
  BtHelpdesk.Core.Tests/      SLA engine + KPI (สำคัญที่สุด)
  BtHelpdesk.Infrastructure.Tests/
```

ตัวอย่างหน้าตา tool (ร่าง ต้องเช็คกับ SDK ตอนทำจริง):

```csharp
[McpServerToolType]
public sealed class SlaTools(IKpiService kpi)
{
    [McpServerTool(Name = "get_sla_performance", ReadOnly = true)]
    [Description("SLA response/resolution % per project for a date range.")]
    public Task<ToolResult<SlaPerformance>> GetSlaPerformance(
        string[]? projectCodes, DateOnly from, DateOnly to, string? severity) => ...
}
```

---

## 4. Ticket model กลาง

Odoo (และระบบอื่นในอนาคต) แปลงเข้ามาเป็นรูปนี้ เพื่อให้ KPI ไม่ผูกกับ Odoo

| ฟิลด์ | หมายเหตุ |
|---|---|
| `ticketId` | id ของเรา (`{source}:{sourceId}`) |
| `source`, `sourceId`, `ticketNumber` | ระบบต้นทาง, id ต้นทาง, เลขที่คนเห็น |
| `projectCode` | รหัสโครงการของ Project Register (map จาก Project/Service ของ Odoo) · `null` = ยังจับคู่ไม่ได้ |
| `serviceSub` | Project Service Sub ใช้เป็น "ระบบ / module" |
| `caseType` | `incident` / `service_request` / `change_request` / `other` |
| `severity` | `critical` / `high` / `medium` / `low` (map จากค่าต้นทาง) + `severityRaw` |
| `status` | `new` / `in_progress` / `pending` / `resolved` / `closed` / `cancelled` + `statusRaw` |
| `pendingReason` | `customer` / `internal` / `vendor` / `null` |
| `assigneeEmployeeId` | `canonicalEmployeeId` + `assigneeMatch` (วิธีจับคู่ เหมือน MCP-PROJECT) |
| `assignedGroup` | `onsite` / `developer` / `technical` / `vendor` |
| `createdAt`, `respondedAt`, `resolvedAt`, `closedAt` | |
| `reopenCount` | |
| `csatScore` | |
| `sla.*` | `responseDueAt`, `resolutionDueAt`, `responseBreached`, `resolutionBreached`, `atRisk`, `pausedMinutes`, `ruleSetVersion` |
| `lastSyncedAt` | |

ตารางใน `bt_helpdesk`:

| ตาราง | ใช้ทำอะไร |
|---|---|
| `tickets` | สถานะล่าสุดของ Ticket (ตามฟิลด์ข้างบน) |
| `ticket_events` | ประวัติเปลี่ยนสถานะ / ผู้รับผิดชอบ (จาก tracking ของ Odoo หรือจากการเทียบตอน sync) |
| `ticket_daily_snapshots` | สถานะของทุก Ticket ที่ยังเปิด ณ สิ้นวัน · **เริ่มเก็บตั้งแต่วันแรกที่ sync** ใช้ตอบ "ยกมาจากเดือนก่อน" และกราฟ backlog แม้ Odoo จะไม่มี history |
| `project_source_map` | Project/Service ของ Odoo ↔ `projectCode` |
| `severity_map`, `status_map` | ค่าต้นทาง ↔ ค่ากลาง (แก้ได้โดยไม่ต้อง deploy) |
| `sla_rule_sets` | กติกา SLA ที่ตกลงแล้ว พร้อมเวอร์ชัน |
| `sync_runs` | เริ่ม/จบ/จำนวน/ข้อผิดพลาด ของแต่ละรอบ (ใช้แสดง Last Sync ข้อ 65–66) |

---

## 5. MCP tools (phase 1)

ทุก tool อ่านอย่างเดียว · ทุก response มี `meta` (รวม `dataSource`: `sample` / `odoo` และ `lastSyncedAt`) · ทุก KPI คืน Ticket ID ที่ใช้คำนวณได้ เพื่อ drill-down

| Tool | ข้อ | ทำได้ตอนนี้? |
|---|---|---|
| `get_integration_health` | 65, 66 | ✅ |
| `get_data_contract` | — | ✅ |
| `list_helpdesk_projects` — โครงการ + มี SLA จาก TOR ไหม + จับคู่กับ Helpdesk แล้วไหม + PM/On-site | 1–4, 56 | ✅ ข้อมูลจริงจาก Today Task API |
| `get_project_sla_profile` — SLA ราย severity, เวลาให้บริการ, ค่าปรับ `sla_breach` | 61, 44, 45 | ✅ ข้อมูลจริง |
| `get_ticket_summary` — นับตามสถานะ / ประเภท / severity / ใหม่ / ปิด / ค้าง / ยกมา / reopen | 5, 7–11, 13, 21 | 🟡 ใช้ข้อมูลตัวอย่าง |
| `list_tickets` — filter: โครงการ, ช่วงวันที่, สถานะ, severity, ผู้รับผิดชอบ, ไม่มีผู้รับผิดชอบ, ผิด SLA, ใกล้ผิด SLA · sort: อายุ | 20, 23, 25, 59 | 🟡 |
| `get_ticket` — รายละเอียด + ประวัติ + ผล SLA | 20, 59 | 🟡 |
| `get_sla_performance` — % ตอบรับ/แก้ไขภายใน SLA, จำนวนผิด, เวลาเฉลี่ย | 14–16, 18, 19 | 🟡 |
| `get_backlog_aging` — bucket 1–3 / 4–7 / 8–14 / >14 วัน | 22 | 🟡 |
| `get_ticket_trend` — รายวัน/สัปดาห์/เดือน: เปิด, ปิด, backlog, SLA % | 12, 60, 63 | 🟡 |
| `get_staff_workload` — Ticket รับ/ปิด/ค้าง/ส่งต่อ ต่อคน + ชั่วโมงจาก Today Task + วันลา | 26–29, 32 | 🟡 |
| `get_problem_hotspots` — ระบบ/module ที่มีปัญหามากสุด | 35 | 🟡 |
| `list_ticket_changes` — change feed (`since` / `nextCursor` / `eventId`) | — | 🟡 |

ยังไม่ทำใน phase 1: ข้อ 6/62 (รอเกณฑ์ Q8), 17 (รอ Q7), 24 (รอ Q9), 33–34, 36–55 (รอ Q11–Q15)

---

## 6. สิ่งที่ทำได้เลยระหว่างรอ Odoo

| ลำดับ | งาน | ผลลัพธ์ | ขึ้นกับ |
|---|---|---|---|
| 1 | โครง solution + `/health` + `/mcp` + auth `x-api-key` + `meta` / error ตาม contract MCP-PROJECT + Dockerfile + Jenkinsfile | MCP ว่างที่ deploy ได้ | — |
| ~~2~~ | ~~Reference client: Today Task~~ | **ตัดออก** (Odoo เป็นแหล่งเดียว) | |
| 3 | SLA engine (ถ้าจำเป็น) | ทำเฉพาะเมื่อ Odoo ไม่มี SLA ตามสัญญาของแต่ละโครงการ | รอดู `/priorities` และ `/services` |
| ~~4~~ | ~~API ใหม่ใน Today Task / Project Register~~ | **ตัดออก** | |
| 5 | Database `bt_helpdesk` + DbUp + repositories | store พร้อม | ตกลงเรื่อง MySQL server |
| 6 | `SampleSource` + ชุดข้อมูลตัวอย่าง (โครงการจริง, Ticket สมมติ) + Sync worker | ข้อมูลไหลครบวงจร | — |
| 7 | KPI tools ทั้งหมดในหัวข้อ 5 | ทดสอบกับ Claude ได้ · ใช้ demo ให้ผู้บริหารเลือกว่าอยากเห็นอะไร | — |
| 8 | `OdooSource` เรียก BT Helpdesk Read-only API (หัวข้อ 2.1) | เปลี่ยนจากข้อมูลตัวอย่างเป็นข้อมูลจริง | ได้ token แล้ว (2026-11-17) · **รอดูโครงสร้าง response จริง** |

ข้อมูลตัวอย่างต้องมี `meta.dataSource = "sample"` ทุก response กันคนเข้าใจผิดว่าเป็นตัวเลขจริง

### SLA engine — กติกาที่ทำเป็น config ไว้ก่อน (รอยืนยัน Q6)

| กติกา | ค่าเริ่มต้นชั่วคราว |
|---|---|
| นับเวลา | ตาม `serviceHours` ใน TOR ถ้าไม่มีใช้ 24×7 |
| วันหยุด | ไม่นับ เมื่อ TOR ระบุเวลาทำการ |
| หยุดนับเวลา | ตอน `pending` = `customer` |
| Reopen | นับต่อจากเวลาเดิม |
| ใกล้ผิด SLA | ใช้เวลาไปแล้ว ≥ 80% |

ทุกค่าเปลี่ยนได้ใน `sla_rule_sets` และผลที่คำนวณจะบันทึก `ruleSetVersion` ไว้ เมื่อกติกาเปลี่ยนจะคำนวณย้อนหลังใหม่ได้

---

## 7. คำถามที่ต้องตอบก่อนเริ่ม (เพิ่มจากไฟล์ 66 ข้อ)

| # | คำถาม | ถามใคร |
|---|---|---|
| T1 | ตกลงใช้ .NET 10 แม้ MCP-PROJECT เป็น NestJS? ใครเป็นคนดูแลระยะยาว | หัวหน้าทีม |
| T2 | `bt_helpdesk` จะวางบน MySQL server เดิม (192.168.10.25) หรือ container แยก | ทีม infra |
| T3 | ขอ API key ของ Today Task integration และ HAOP integration แยกสำหรับ MCP ตัวนี้ (ไม่ใช้ key ร่วมกับ MCP-PROJECT) | เจ้าของระบบ Today Task / HAOP |
| T4 | ชื่อและ path: `MCP-HELPDESK` · `https://haop.betimes.biz/api/helpdesk/mcp` ใช้ได้ไหม | หัวหน้าทีม / ทีม infra |
| T5 | phase 1 ใช้ `x-api-key` ซึ่งแยกไม่ได้ว่าใครเรียก จึงกรองสิทธิ์รายโครงการ (ข้อ 56) ไม่ได้ จนกว่าจะมี Entra ID รับได้ไหม | ผู้บริหาร |
| T6 | ข้อมูล Case มีชื่อและอีเมลผู้แจ้ง (ยืนยันแล้ว 2026-11-17) และรายละเอียดปัญหาของหน่วยงานลูกค้า · MCP จะส่งข้อมูลนี้ให้ Claude อ่าน · ฟิลด์ไหนส่งได้ ฟิลด์ไหนต้องตัดหรือปิดบัง (เช่นส่งแค่ชื่อหน่วยงาน ไม่ส่งชื่อคน/อีเมล/เบอร์) · ใช้ field whitelist และใส่ `dataClassification` ใน `meta` แบบ MCP-PROJECT | ผู้บริหาร / เจ้าของข้อมูล (PDPA) · **ตัดสินแล้ว 2026-11-17**: ผู้ใช้คือผู้บริหารผ่านบัญชี Claude ของบริษัท → ส่งชื่อเจ้าหน้าที่ / PM และ `case_subject` · ซ่อน `problem_*_remark` และ `work_email` |
