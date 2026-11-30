# Meeting Minutes — ติดตามและตรวจสอบการใช้งานระบบ Check-in/Check-out

| Field          | Value                     |
|----------------|---------------------------|
| Meeting Date   | 21 ตุลาคม 2569 (2026-10-21) |
| Meeting Time   | 13:50 – 14:56 (1h 5m 49s) |
| Location       | Online (Teams) |
| Meeting Type   | REVIEW |
| Organizer      | Kanokon Sinpetra (Au) |
| Note Taker     | AI Transcription + Manual |
| MOM ID         | MOM_20261021_REVIEW |

---

## 1. Attendees

| # | Name | Role | Organization | Present |
|---|------|------|-------------|---------|
| 1 | Kanokon Sinpetra (Au) | ผู้จัดการ / Organizer | Betimes Solutions | ✅ |
| 2 | Khantipong Damkham (Beer) | Team Lead | Betimes Solutions | ✅ |
| 3 | Preravit Sroemsakulwat (Four/โฟร์) | Developer (ระบบ Check-in) | Betimes Solutions | ✅ |
| 4 | Phattaraphon Kongmongkhon (Day/เดย์) | Developer (Project Register) | Betimes Solutions | ✅ |
| 5 | Mantana Pinatha (Bow/โบว์) | Coordinator / Tester | Betimes Solutions | ✅ |
| 6 | Irin Phiphitkhanawat (Gift/กิ๊ฟ) | Support | Betimes Solutions | ✅ |

---

## 2. Agenda

| # | Topic | Presenter | Duration |
|---|-------|-----------|----------|
| 1 | สถานะระบบ Check-in/Check-out (SharePoint เก่า) | Au / Beer | 10 min |
| 2 | ปัญหาข้อมูลพนักงาน (ชื่อไม่อัปเดต) | Au / Bow | 10 min |
| 3 | เชื่อมต่อ Project Register กับ Check-in (พิกัดไซต์งาน) | Au / Day / Four | 15 min |
| 4 | สาธิตระบบ Check-in/Check-out ใหม่ (HAOP) | Four | 20 min |
| 5 | Action Items + มอบหมายงาน | Au | 10 min |

---

## 3. Discussion Summary

### Topic 1: สถานะระบบ Check-in เก่า (SharePoint)

**Discussion:**
- ระบบ Check-in เดิมใช้ SharePoint List + Power Automate sync ข้อมูลมา
- ปัญหาหลัก: พนักงานเช็คอินจากพิกัดอื่นที่ไม่ใช่ไซต์ที่ประจำอยู่ เช่น อยู่ที่ DBD แต่ขึ้น check-in ที่ประกันสังคม เพราะระบบเก่ามีโหมด Remote Work ที่เช็คอินได้ทุกที่แล้วระบบจับพิกัดใกล้สุดให้
- พี่ Au ต้องคอยถามพนักงานทีละคนว่าทำไมเช็คอินผิดที่ → เสียเวลามาก

**Decision:**
- ยกเลิกโหมด Remote Work ในระบบใหม่ → ต้องเลือกไซต์ก่อนเช็คอิน
- ถ้าอยู่นอกรัศมี ต้องกรอกเหตุผลก่อนเช็คอินได้

**Open Issues:**
- ไม่มี

---

### Topic 2: ปัญหาข้อมูลพนักงาน (ชื่อไม่ตรง)

**Discussion:**
- ข้อมูลชื่อ-นามสกุลในระบบไม่ตรงกับข้อมูลจริง (เช่น พนักงานเปลี่ยนชื่อแล้วไม่อัปเดต)
- โบว์ต้องมาดูแลเรื่องนี้

**Decision:**
- โบว์เลือกน้อง 3-4 คนมาช่วยอัปเดตข้อมูลชื่อพนักงานในระบบให้ถูกต้อง
- เช็คข้อมูลเสร็จแล้วนัดประชุมอีกทีเพื่อดูผล

**Open Issues:**
- ไม่มี

---

### Topic 3: เชื่อมต่อ Project Register กับ Check-in (พิกัดไซต์งาน)

**Discussion:**
- ปัจจุบัน Project Register (ของ Day) ยังไม่มีพิกัดสถานที่ → ระบบ Check-in (ของ Four) ไม่สามารถ auto-detect ไซต์จากโครงการได้
- พี่ Au ให้ Day เพิ่มฟิลด์ในฟอร์มโครงการ:
  - **ชื่อสถานที่** (site name)
  - **พิกัด** (latitude, longitude) — ให้ PM/Project Co ก๊อปจาก Google Maps มาวาง
  - **รัศมีเช็คอิน** (default 100 เมตร)
- เมื่อโครงการมีพิกัดแล้ว → ระบบ Check-in ของ Four จะดึงจาก Project Register มาเป็นไซต์ให้เลือกตอนเช็คอิน

**Decision:**
- Day เพิ่มฟิลด์พิกัด + ชื่อสถานที่ + รัศมีในฟอร์มสร้างโครงการ ✅ (ทำแล้ว)
- Four ดึงข้อมูลไซต์จากตาราง `m_projects` ของ Project Register แทนการสร้างไซต์เองในระบบ Check-in
- PM/Project Co ช่วยใส่พิกัดตอนประกาศโครงการ

**Open Issues:**
- ยังต้อง map ข้อมูลพนักงานประจำไซต์ (จาก Project Register) กับระบบ Check-in ให้สมบูรณ์

---

### Topic 4: สาธิตระบบ Check-in/Check-out ใหม่ (HAOP)

**Discussion:**
- Four สาธิตระบบ Check-in ใหม่ที่อยู่ใน HAOP ให้ดู:
  - เลือกรูปแบบการทำงาน: **Office Site / WFH / อบรมภายนอก**
  - เลือกไซต์งาน → ระบบแสดงไซต์ที่ใกล้ที่สุดให้ + บอกว่าอยู่ในหรือนอกรัศมี
  - ถ้าอยู่นอกรัศมี → กรอกเหตุผล
  - มีตรวจจับมาสาย (เทียบกับ `workStartTime`) + ออกก่อนเวลา
  - พนักงานดูประวัติลงเวลาตัวเองได้
  - HR/Admin ดูของทุกคนได้

- **เรื่องเคส "ไปแทนคน":** พนักงาน A ประจำไซต์ DBD แต่ถูกส่งไปไซต์ MOI แทน → ระบบจะขึ้นไซต์ MOI ให้เลือกปกติ แต่ A ไม่มีชื่อในรายชื่อพนักงานประจำ MOI → ให้กรอกเหตุผลว่า "มาแทนใคร" แล้ว report จะเห็นว่ามีคนเช็คอินนอกไซต์หลัก

- **ตั้งค่า:**
  - เวลาเริ่ม/เลิกงาน (ตอนนี้ตั้งรวมทั้งบริษัท ยังไม่แยกรายไซต์)
  - Cut-off time สำหรับคนทำงานข้ามเที่ยงคืน
  - ค่าผ่อนผัน check-out ก่อนเวลา (บางไซต์เขาไล่ปิดตึก 30 นาทีก่อน)
  - พี่ Au ขอให้ทำแยกรายไซต์ด้วยในอนาคต (เพราะแต่ละไซต์เวลาราชการไม่เหมือนกัน)

- **เรื่องระบบลา:** Four เตรียมโครงสร้างไว้แล้ว (เวลาพักกลางวัน, ลาครึ่งเช้า/บ่าย) แต่ยังไม่เสร็จ → เดี๋ยวคุยกับพี่ปุ๋ย (HR Director) อีกที

**Decision:**
- ทำระบบใหม่ (HAOP) เลย ไม่ทำระบบเก่า (SharePoint) ต่อ
- ยกเลิกโหมด Remote Work → ต้องเลือกไซต์เสมอ
- รัศมีเช็คอิน default 100 เมตร (เปลี่ยนได้ตามไซต์)
- Report/MCP ที่พี่ Au ขอ: **ใครเช็คอินนอกไซต์ / ใครเช็คอินนอกรัศมี / ใครมาสาย**

**Open Issues:**
- เรื่องแยกเวลาทำงานรายไซต์ → ทำทีหลัง (ขึ้นระบบพื้นฐานก่อน)
- เรื่องค่าผ่อนผัน check-out รายไซต์ → ทำทีหลัง
- ระบบลา → รอคุยกับพี่ปุ๋ย

---

### Topic 5: งานของโบว์ — อัปเดตข้อมูล + TOR import

**Discussion:**
- พี่ Au มอบหมายโบว์:
  1. เลือกน้อง 3-4 คนมาอัปเดตข้อมูลชื่อพนักงาน
  2. เอา TOR จากโครงการที่ยังออนอยู่ มาใช้ skill ของ Day แปลงเป็น JSON แล้วนำเข้าระบบ Project Register
  3. เพิ่มชื่อพนักงานประจำไซต์ (manual) ในแถบ "พนักงานประจำโครงการ"

**Decision:**
- โบว์ตั้ง group แล้วนัดคุยกับ Day + Four เพื่อ test ระบบ
- ระหว่างรอ → Day กับ Four คุยกันนอกรอบได้ แต่สรุปกลับมาใน group

**Open Issues:**
- ไม่มี

---

## 4. Decisions Made

| # | Decision | Impact | Agreed By |
|---|----------|--------|-----------|
| 1 | ทำระบบ Check-in ใหม่ (HAOP) แทนระบบเก่า (SharePoint) | ไม่ต้อง maintain ระบบเก่า | Au |
| 2 | Day เพิ่มพิกัดไซต์ในฟอร์มโครงการ (Project Register) | Four ดึงข้อมูลไซต์จาก m_projects ได้ | Au |
| 3 | ยกเลิกโหมด Remote Work → ต้องเลือกไซต์เสมอ | ป้องกันเช็คอินผิดที่ | Au |
| 4 | รัศมีเช็คอิน default 100 เมตร | ตั้งรวม แต่แยกรายไซต์ได้ | Au |
| 5 | ถ้าอยู่นอกรัศมี → กรอกเหตุผล (free text ก่อน) | ติดตามพนักงานที่เช็คอินนอกไซต์ได้ | Au, Four |
| 6 | โบว์เลือกน้อง 3-4 คนมาอัปเดตข้อมูลชื่อพนักงาน | ข้อมูลในระบบตรงกับจริง | Au |
| 7 | is_office = 1 ไม่แสดงใน TodayTask | ไซต์ที่เป็น office ไม่ขึ้นเป็นโครงการ | Au, Day |

---

## 5. Action Items

| # | Action | Owner | Due Date | Priority | Status |
|---|--------|-------|----------|----------|--------|
| 1 | เพิ่มฟิลด์พิกัด (lat/lng/radius/is_office) ในฟอร์มโครงการ | Day (เดย์) | ✅ เสร็จแล้ว | High | Done ✅ |
| 2 | เพิ่ม work_start_time/work_end_time ดึงจาก TOR อัตโนมัติ (parse sla.serviceHours) | Day (เดย์) | ✅ เสร็จแล้ว | High | Done ✅ |
| 3 | แก้ trigger m_projects → projects ไม่ sync is_office=1 ไป TodayTask | Day (เดย์) | ✅ เสร็จแล้ว | Medium | Done ✅ |
| 4 | เลือกน้อง 3-4 คนมาอัปเดตชื่อพนักงานในระบบ | Bow (โบว์) | 2 สัปดาห์ | High | Open |
| 5 | เอา TOR โครงการที่ยังออน มาแปลง JSON แล้วนำเข้า Project Register | Bow (โบว์) | 2 สัปดาห์ | Medium | Open |
| 6 | เพิ่มชื่อพนักงานประจำไซต์ (manual) ในแถบพนักงานประจำโครงการ | Bow (โบว์) | 2 สัปดาห์ | Medium | Open |
| 7 | ระบบ Check-in ใหม่ดึงไซต์จาก m_projects (Project Register) | Four (โฟร์) | TBD | High | Open |
| 8 | ทำ Report/MCP: ใครเช็คอินนอกไซต์/นอกรัศมี/มาสาย | Four (โฟร์) | TBD | Medium | Open |
| 9 | Alert พื้นที่เก็บข้อมูลเต็ม (disk space) ก่อนพนักงานเช็คอินไม่ได้ | Four (โฟร์) | TBD | Low | Open |
| 10 | Day + Four + Bow คุยนอกรอบ แล้วสรุปกลับมาใน group | Day, Four, Bow | ต่อเนื่อง | Medium | Open |

---

## 6. Next Meeting

| Field | Detail |
|-------|--------|
| Date | ~2 สัปดาห์หลังจากนี้ (หลัง Bow อัปเดตข้อมูลเสร็จ) |
| Time | TBD |
| Agenda (tentative) | ดูผลอัปเดตข้อมูลพนักงาน + ดูระบบ Check-in ใหม่ที่เชื่อมกับ Project Register |

---

## 7. Attachments / References

| # | Document | Description |
|---|----------|-------------|
| 1 | Teams Recording (1h 5m 49s) | บันทึกการประชุม + Transcript |
| 2 | ระบบ Check-in/Check-out (HAOP) | สาธิตจอจริงโดย Four |
| 3 | Project Register — ฟอร์มสร้างโครงการ | แสดงฟิลด์ใหม่ lat/lng/radius/is_office |

---

## 8. Approval

| Role | Name | Date |
|------|------|------|
| Organizer | Kanokon Sinpetra (Au) | |
| Note Taker | AI + Day | 2026-10-21 |

---

## 9. สรุปส่ง Line (Line Summary Template)

```text
สรุปประชุม ติดตามและตรวจสอบการใช้งานระบบ Check-in/Check-out
วันที่ 21 ต.ค. 2569
ผู้เข้าร่วม Au, Beer, Four, Day, Bow, Gift

ประเด็น

1. ระบบ Check-in เก่า (SharePoint)
  1.1 พนักงานเช็คอินผิดที่ เพราะมีโหมด Remote Work เลือกได้ทุกที่
  1.2 มติ: ยกเลิก Remote Work ในระบบใหม่ → ต้องเลือกไซต์เสมอ

2. เชื่อม Project Register กับ Check-in
  2.1 Day เพิ่มฟิลด์พิกัด (lat/lng) + รัศมีเช็คอิน + is_office ในฟอร์มโครงการ (เสร็จแล้ว)
  2.2 เวลาเข้า-ออกงาน (work_start_time/work_end_time) ดึงจาก TOR อัตโนมัติ (เสร็จแล้ว)
  2.3 Four ดึงข้อมูลไซต์จาก m_projects ไปใช้ในระบบ Check-in

3. ระบบ Check-in ใหม่ (HAOP)
  3.1 Four สาธิตจอจริง: เลือกไซต์ → ตรวจรัศมี → กรอกเหตุผลถ้าอยู่นอก → มาสาย/ออกก่อน
  3.2 มติ: ทำระบบใหม่เลย ไม่ทำระบบเก่าต่อ
  3.3 รัศมี default 100 เมตร แยกตั้งรายไซต์ได้

4. งานของ Bow
  4.1 เลือกน้อง 3-4 คนมาอัปเดตชื่อพนักงานให้ถูกต้อง
  4.2 เอา TOR โครงการที่ยังออน มาแปลง JSON นำเข้า Project Register
  4.3 เพิ่มชื่อพนักงานประจำไซต์ในระบบ

Next Step
  1. Bow: เลือกคนมาอัปเดตข้อมูล + เอา TOR มานำเข้า (2 สัปดาห์)
  2. Four: เชื่อมระบบ Check-in กับ m_projects + ทำ Report คนเช็คอินนอกไซต์
  3. Day + Four + Bow: คุยนอกรอบแล้วสรุปกลับมาใน group
  4. นัดประชุมอีกทีหลัง Bow อัปเดตข้อมูลเสร็จ
```
