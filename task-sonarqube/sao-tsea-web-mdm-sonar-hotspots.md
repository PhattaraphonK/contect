# sao-tsea-web-mdm — Security Hotspots

- **Repo:** `C:\Users\DaySz\Desktop\SAO\sao-tsea-web-mdm` · branch `master`
- **ที่มา:** รายการที่เจ้าของส่งมา (2026-11-30) · XSS (High) 2 ตัว · **ผลตรวจ: Safe ทั้ง 2 ตัว ไม่ต้องแก้โค้ด รอกด Safe ใน Sonar**

| # | ไฟล์ | จุด | ผล |
|---|---|---|---|
| 1 | `manage-ref-docs/search-docs/components/list-search-docs/list-search-docs.component.ts` บรรทัด 47 | `bypassSecurityTrustResourceUrl(environment.searchDocsEmbledUrl)` | ✅ Safe |
| 2 | `shared/google-map-embed/google-map-embed.component.ts` บรรทัด 125 | `bypassSecurityTrustResourceUrl(url)` | ✅ Safe |

- Angular ไม่ยอมให้ใส่ URL ลง `<iframe [src]>` ถ้าไม่ผ่าน `bypassSecurityTrustResourceUrl` จึงต้องใช้ วิธีนี้ปลอดภัยเมื่อ URL มาจากแหล่งที่ไว้ใจได้
- ไม่มีจุดอื่นใน `src` ที่เรียก `bypassSecurityTrust…` (ตัวไฮไลต์ autocomplete ถูกแก้ไปแล้วใน `632b3a0`)

## 1. iframe ค้นหาเอกสาร

URL มาจากค่าคงที่ใน environment ที่ฝังตอน build ผู้ใช้แก้ไม่ได้ ไม่ได้มาจาก URL, API หรือช่องกรอก

> The iframe URL is a build-time constant (environment.searchDocsEmbledUrl, the SES search UI on the e-Audit domain); no user input, query parameter or API response reaches it. Angular requires a trusted ResourceUrl for an iframe src, so the bypass is the intended API here.

## 2. แผนที่ Google แบบ embed

- `parseCoordinates()` แปลง lat/lng เป็นตัวเลขที่ finite และตรวจช่วงค่า ±90 / ±180 ถ้าไม่ผ่านจะได้ `null` และไม่สร้าง URL
- `buildEmbedUrl()` ใช้ host `https://maps.google.com` ตายตัว และ zoom ผ่าน `Math.round()`
- ข้อความที่ผู้ใช้พิมพ์จึงเข้าไปใน URL ไม่ได้

> The URL is built only from numbers: parseCoordinates() converts lat/lng to finite numbers and range-checks them (null otherwise, so no URL is built), the zoom goes through Math.round(), and the host is the fixed https://maps.google.com embed endpoint. No user-typed text can reach the URL.
