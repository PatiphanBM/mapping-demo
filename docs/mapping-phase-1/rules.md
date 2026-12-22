---
title: กฎและการตัดสินใจที่ mapping ต้องทำตาม
status: review
last_updated: 2026-12-17
---

# กฎและการตัดสินใจที่ mapping ต้องทำตาม

> คัดจากเอกสารกลางของโปรเจค Insurance Validation · **ID ตรงกับต้นฉบับ** (`BR-xxx` = กฎธุรกิจ, `D-xx` = การตัดสินใจของโปรเจค) อ้างด้วย ID ได้เลย · เลขที่ข้ามไป = ไม่เกี่ยวกับ mapping
> **สถานะ:** ✅ ผู้ใช้ / business ยืนยันแล้ว · 🔶 ข้อเสนอ ยังไม่ยืนยัน · 📜 พฤติกรรมของ legacy ที่ยกมา (ยังไม่มีใครยืนยันว่าเป็นกฎธุรกิจ)
> **ขอบเขต:** "ทุก partner" = กฎกลาง · "MTLS" = หลักฐานมาจาก partner เดียว — **อย่าถือว่าเป็นกฎกลาง**
> ข้อไหนไม่ชัดหรือขัดกับที่เห็นในไฟล์ / โค้ด → เขียนลง `plan.md` §คำถามถึง Dev 1 ห้ามตีความเอง

## 1. เส้นแบ่งงาน — อะไรเป็นงาน mapping

### D-06 เส้นแบ่งงาน: mapping / validate / Client API

| สิ่งที่เปลี่ยนตาม | ใครทำ | ตัวอย่าง MTLS |
|---|---|---|
| **partner** | **mapping** | แปลงวันที่, `-` → null, column ผู้รับประโยชน์ 1/2 → array, ค่าคงที่ `MTLSPA` / `MTL2` / agent `74000490` / sale channel `FILE`, `P` / `C` → `NEW` / `CANCELLED`, ความสัมพันธ์ `PRIMARY`, ผู้รับประโยชน์ว่าง → "ทายาทตามกฎหมาย" |
| **product** | Orders (stage product) | เบี้ย ทุน เพดาน ช่วงอายุ commission รหัสแผน AS400 — อ่านจาก config |
| **ข้อมูลตัวลูกค้า / MCIS** | Client API (Orders เรียก) | แยกชื่อ / คำนำหน้า / ที่อยู่, หารหัสพื้นที่, เลขบัตร, อาชีพ, blacklist / AML, ความสัมพันธ์ผู้รับประโยชน์ |
| **ค่าที่ผิด** | UW | แก้ที่ original แล้วตรวจใหม่ |

- **ทำไม:** partner ใหม่ = เพิ่ม mapping config อย่างเดียว ไม่แตะการตรวจ · product เปลี่ยน = แก้ config ไม่แตะ mapping ของทุก partner
- **ห้าม:** mapping แยกชื่อ / ที่อยู่ (legacy แยกผิดแล้วไม่มีใครรู้ — คำนำหน้า `น.ส.` หายเสมอ) · mapping เติมค่าที่ได้จาก package (เบี้ย ทุน) ลงใบ

| ID | กฎ | ขอบเขต | สถานะ | เหตุผล |
|---|---|---|---|---|
| BR-026 | เปลี่ยนตาม partner → mapping · เปลี่ยนตาม product → validate · ข้อมูลตัวลูกค้า → Client API · แก้ค่าที่ผิด → UW (= D-06) | ทุก partner | ✅ | partner ใหม่ไม่แตะ validate, product เปลี่ยนไม่แตะ mapping |
| BR-025 | package ที่ partner ขายเป็นข้อตกลงกับ partner → **mapping config ใส่ค่าคงที่** (MTLS: `MTLSPA` / `MTL2`) | ทุก partner | ✅ | ค่าถูกตรึงตาม version ของ mapping config — ตรวจงานเก่าซ้ำยังได้ package เดิม · legacy ฝังในโค้ดต่อ partner ต้อง compile ใหม่ |
| BR-024 | ค่าที่ได้จาก package (ทุน เบี้ย commission รหัสแผน) มาจาก config **ไม่เขียนลงใบ** | ทุก partner | 📜 | ใบเก็บแค่สิ่งที่ partner ส่ง |
| BR-040 | ใบเก็บชื่อ / ที่อยู่เป็น**ข้อความตามที่ partner ส่ง** — Client API แยกเอง | ทุก partner | ✅ | การแยกต้องใช้ master และต้องให้คนแก้ได้ |
| BR-041 | ข้อความจาก partner (อาชีพ คำนำหน้า ความสัมพันธ์) แปลงเป็น master ผ่าน alias **ที่ Client API** ไม่ใช้กฎเดาจากรูปแบบ | ทุก partner | 🔶 | กฎเดาของ legacy ผิด: MTLS ใช้ "ยาวไม่เกิน 4 ตัว = รหัส" ซึ่งผิดกับคำว่า `ทหาร` |

## 2. การส่งเข้า Orders

### D-02 Insurance Validation เป็นเจ้าของใบคำขอ (original) แต่ผู้เดียว
- **ตัดสิน:** มีแค่ service Orders ที่เขียนตารางใบคำขอ — mapping ส่งผ่าน API · Orders ประกาศ contract (JSON Schema) แล้ว mapping map จาก source → path ใน contract
- **ทำไม:** legacy ให้ mapping เขียนตารางปลายทางเอง ทำให้ mapping ผูกกับ schema ของทุก domain · ใบมี 2 ฝ่ายเขียน (mapping + UW) ต้องมีที่เดียวคุม
- **ห้าม:** เขียนตารางของ Orders ตรง (`non_motor.*`)

### D-03 mapping ส่งทีละใบผ่าน HTTP แบบบันทึกอย่างเดียว
- **ตัดสิน:** `POST /api/pa/orders` 1 request = 1 ใบ · mapping **รอผลการบันทึก** แต่**ไม่รอผลตรวจ** (ตรวจแบบ async) · **mapping คุมความขนานเอง** — Orders ตอบ `429` ถ้าเกิน · ส่ง `sourceRowNo` มาด้วย
- **ทำไม:** mapping ต้องรู้ทันทีว่าแถวไหนรับ / ไม่รับ เพื่อเขียน delivery log · 1 ใบต่อ request retry ง่าย
- **ไม่เลือก:** batch หลายใบต่อ request · ส่งผ่าน Kafka ตั้งแต่ mapping (ต้องมี topic ตอบผล reject กลับ debug ยากช่วง UAT — เปลี่ยนภายหลังได้)

### D-04 API reject ได้แค่ผิด contract กับใบซ้ำ
- **ตัดสิน:** `400` = ผิดโครงสร้าง / ชนิดข้อมูล · `409` = ใบซ้ำที่ผ่านแล้ว · **ข้อมูลผิดทางธุรกิจ Orders รับเข้า** แล้วไปเป็น validation message
- **ผลต่อ mapping:** ค่าที่แปลงชนิดไม่ได้ (เช่น วันที่ `-293`) **ส่งเป็น `null` + ค่าดิบใน `extras.unparsed`** แทนการทิ้งแถว — ใบที่ไม่เข้าระบบ UW มองไม่เห็นและแก้ไม่ได้
- **ห้าม:** mapping ตัดแถวทิ้งเพราะ "ข้อมูลธุรกิจไม่ครบ" — ความครบถ้วนตรวจที่ Orders

### D-05 / D-46 ใบซ้ำ: ยังไม่ผ่าน → แทนที่, ผ่านแล้ว → reject
- **ตัดสิน:** `sourceReference` เดิมของ partner เดิม: ใบเดิม `RECEIVED` / `EXCEPTION` / `TECHNICAL_HOLD` → แทนที่ด้วยข้อมูลใหม่แล้วตรวจใหม่ (`200` + `replaced: true`) · ใบเดิม `PASSED` / `CANCELLED` → `409` · **ส่งซ้ำด้วย idempotency key เดิม → ผลเดิม** (`200` + `replayed: true`)
- **ทำไม:** ทางแก้ใบที่ข้อมูลผิดคือ**ให้ partner ส่งรายการนั้นมาใหม่**

### D-44 idempotency key
- **ตัดสิน:** key = `(fileJobId, sourceRowId, outputKey)` · Orders จำ**ทุก key ที่เคยรับ** (ไม่ใช่แค่ล่าสุด)
- **ทำไม (ตัวอย่าง):** ไฟล์ 1024 ส่ง POL001 เบี้ยผิด → ไฟล์ 1030 ส่งฉบับแก้ (แทนที่) → retry ค้างของไฟล์ 1024 มาถึงทีหลัง → ต้องได้ `200 replayed` ไม่ใช่แทนที่กลับด้วยข้อมูลเก่า
- **ผลต่อ mapping:** retry ของแถวเดิมต้องใช้ key เดิมเสมอ · key ต้องคงที่ข้ามการรันใหม่

### D-07 หลักฐาน as-received อยู่ที่ mapping
- ใบใน Orders ชี้กลับหลักฐานด้วย `fileJobId` / `sourceRowId` · **Source Table ของ mapping = หลักฐานว่า partner ส่งอะไรมา** (Orders ไม่เก็บสำเนา) — ห้ามลบ / แก้แถวใน Source Table
- Orders ไม่เก็บว่าค่าใดมาจาก partner หรือ mapping เติม — ดูได้จาก Source Table + mapping config version (D-06)

### D-23 `sourceRowNo` ต้องเป็นลำดับในไฟล์ (Orders ใช้นับเพดานกรมธรรม์)
- **ตัดสิน:** Orders นับใบของคนเดียวกันเพื่อตรวจเพดานกรมธรรม์ต่อคน โดยเรียงตาม **(เวลารับไฟล์ครั้งแรก, `sourceRowNo`)** ไม่ใช่ตามลำดับที่ API ได้รับ
- **ทำไม:** mapping ส่งขนาน ลำดับที่ API ได้รับจึงไม่ตรงกับไฟล์ — ต้องได้ผลเดียวกันทุกครั้งและตรงกับ legacy
- **ผลต่อ mapping:** `sourceRowNo` ต้อง**คงที่และสะท้อนลำดับแถวในไฟล์** (ส่งซ้ำ / retry ใช้เลขเดิม) — จะใช้ลำดับแถวที่อ่าน หรือ `nSeq` ในไฟล์ = คำถามข้อ 6 ใน §6

### D-80 mapping ส่ง `fileReceivedAt` — เวลารับไฟล์ที่ Orders ใช้เรียงใบ (ตอบ Q4, 2026-11-16)
- **ตัดสิน:** contract `pa-order/1` เพิ่ม `fileReceivedAt` (optional, date-time มี offset) ระดับเดียวกับ `fileName` = เวลาที่ Mapping รับไฟล์และสร้าง File Job ครั้งแรก (`FileJob.CreatedAt` — M-09 / M-23) · Orders เรียงใบด้วย `(fileReceivedAt, sourceRowNo)` ไม่ส่ง → ใช้เวลาที่ Orders รับใบแทน
- **ผลต่อ mapping:** ทุกแถวของไฟล์เดียวกันส่งค่า**เดียวกัน** · resume / retry / ส่งซ้ำใช้ค่าเดิม · ส่งทุกแถวที่มาจากไฟล์ · ดู [contract-pa-order.md](contract-pa-order.md) §3
- **ทำไม:** เลขแถวเริ่มนับใหม่ทุกไฟล์ — Orders ต้องรู้ว่าไฟล์ไหนมาก่อน (ไฟล์ 9 ต.ค. แถว 500 มาก่อนไฟล์ 10 ต.ค. แถว 3) · เวลาที่ Orders รับแต่ละใบใช้ไม่ได้เพราะ mapping ส่งขนาน
- **ฝั่ง Orders (ไม่ใช่งาน mapping):** phase 1 นับเฉพาะใบก่อนหน้าที่เข้าระบบแล้ว ไม่ตรวจซ้ำเมื่อใบมาไม่ตามลำดับ · นับจากตารางของ Orders ชั่วคราว ของจริงต้องเช็คกรมธรรม์จาก AS400 (ยังไม่ตกลงวิธี)

### D-36 ยอดแถวที่ส่งไม่สำเร็จดูที่ mapping
- **ตัดสิน:** หน้า UW มีสรุปต่อไฟล์ (นับต่อ `fileJobId` แยกตามสถานะของใบ — นับเฉพาะใบที่รับเข้าแล้ว) · **ยอดแถวทั้งไฟล์ / แถวที่ส่งไม่สำเร็จ (`409` / `400`) อยู่ที่ delivery log ของ mapping** · mapping ส่ง `fileName` มาด้วยเพื่อแสดงชื่อไฟล์
- **ผลต่อ mapping:** delivery log ต้องตอบได้ว่าไฟล์หนึ่งมีกี่แถว ส่งสำเร็จ / ไม่สำเร็จเท่าไร แถวไหน เพราะอะไร (คำถามข้อ 7 ใน §6)

### D-15 id = uuid v7
- id ทุกตัวที่ระบบสร้างใช้ **uuid v7** (เรียงตามเวลา) ห้าม v4 · โครง repo Mapping มี `Uuid.NewV7()` ให้แล้ว

## 3. กฎของข้อมูล (การรับงานและกันซ้ำ)

| ID | กฎ | ขอบเขต | สถานะ | เหตุผล / ที่มา |
|---|---|---|---|---|
| BR-001 | ไฟล์เดิมห้ามรับซ้ำ — ใช้ content hash | ทุก partner แบบไฟล์ | 🔶 | กันใบคำขอซ้ำทั้งชุด · legacy เช็คด้วยชื่อไฟล์ |
| BR-002 | ใบซ้ำ (partner + `sourceReference`) ยังไม่ผ่าน → แทนที่ (ข้อมูล partner ทับที่ UW แก้) · ผ่าน / ยกเลิกแล้ว → reject (= D-05) | ทุก partner | ✅ | เลขอ้างอิงระบุใบได้ 1 ใบ |
| BR-003 | กันซ้ำด้วยเลขอ้างอิงใบคำขอ **ไม่ใช่เลขบัตร** | ทุก partner | ✅ | 1 คนมีหลายใบได้ — ไฟล์ตัวอย่าง MTLS มี 756 คนที่มี 2 ใบในไฟล์เดียว |
| BR-010 | แถวยกเลิก (`C`) ส่งเป็นใบ `CANCELLED` — Orders เก็บไว้ ไม่ตรวจ ไม่เข้าคิว UW | MTLS (อาจเป็นกลาง?) | ✅ | ฝ่ายขายออกหมายเลข PA ที่หน้าร้านแล้วลูกค้ายกเลิก ต้องมี record ว่าเลขนี้ถูกยกเลิก · แถว `C` ข้อมูลไม่ครบ (ชื่อ "ยกเลิก", วันที่ `-293`, เงิน 0) |
| BR-011 | แถว `C` ที่หมายเลข PA เคยรับเป็นงานใหม่แล้ว → reject | MTLS | 🔶 | เป็นการยกเลิกภายหลัง (นอก phase 1) · ❓ MTLS ยกเลิกภายหลังผ่านช่องทางไหน |
| BR-035 | ชื่อผู้รับประโยชน์ว่าง → **mapping เติม "ทายาทตามกฎหมาย" 100%** | **MTLS เท่านั้น** | ✅ | กฎใหม่ (legacy ปล่อยชื่อว่างแต่ insert ผู้รับประโยชน์คนที่ 1 เสมอ) · ค่า default ของ partner เป็นงาน mapping |
| BR-021 | ค่าคงที่ของ MTLS: product `MTLSPA`, package `MTL2`, agent `74000490` | MTLS | 📜 | legacy hard code ในโปรแกรม MTLS · ตัวเลขเบี้ย / ทุนไม่ใช่งาน mapping |

## 4. ข้อมูลไฟล์ MTLS (ใช้ประกอบ ไม่ใช่กฎ)

- ไฟล์ Excel `.xls` (encoding cp874) 1 sheet, header ภาษาไทย 19 column · 1 แถว = 1 ใบคำขอ = ผู้เอาประกัน 1 คน (= ผู้ถือกรมธรรม์), ผู้รับประโยชน์สูงสุด 2 คน
- `sourceReference` = หมายเลข PA (`PF` + 6 หลัก) · ไม่มีไฟล์ confirm / cancel
- ชื่อผู้เอาประกันมีคำนำหน้า `นาย` / `นางสาว` / `นาง` ติดกับชื่อไม่มีช่องว่าง · ชื่อผู้รับประโยชน์ไม่สม่ำเสมอ (`น.ส.` / `นส.` / `ด.ญ.` / ไม่มีคำนำหน้า) — **mapping ส่งตามที่เป็น ไม่แยก** (D-06)
- ที่อยู่ลงท้ายด้วยรหัสไปรษณีย์ทุกแถว · อาชีพเป็นข้อความ 59 ค่า ไม่มีรหัส · ความสัมพันธ์ผู้รับประโยชน์ 17 ค่า (บุตร, ภรรยา, มารดา, …) — ส่งเป็นข้อความ
- ไฟล์ตัวอย่าง: 2,556 แถว (`P` 2,553 / `C` 3) · เบี้ย 180 ทุกแถว · คุ้มครอง 1 ปี

## 5. ขอบเขตและโครงของงาน

### D-01 phase 1 = PA / `MTLS`
- product group PA, partner แรก `MTLS` · ไม่รวมออกกรมธรรม์ / confirm / cancel
- **ห้าม:** ใส่ field ของ partner อื่นล่วงหน้าโดยไม่มีหลักฐาน · ตั้งชื่อ field ผูกกับ MTLS (เช่น `cPol_no`) — ใช้ชื่อกลาง (`sourceReference`)

### D-70 UAT 2026-12-15 · mapping อยู่ในขอบเขต
> **⚠️ แก้โดย D-81 (2026-11-19):** go / no-go **11-30** · เริ่ม UAT **2026-12-01**

- ขอบเขตขั้นต่ำ: อ่านไฟล์ MTLS · config mapping ของ MTLS → JSON `pa-order/1` · ส่งเข้า `POST /api/pa/orders` + delivery log + retry
- ไม่ทำ: partner อื่น · แผน modernization แบบ Windows Service
- **ห้าม:** ใช้ข้อมูลส่วนบุคคลจริงในไฟล์ทดสอบ · รับงานแทรกหลัง 2026-12-04 ที่ไม่บล็อก UAT โดยไม่คุยกับ PM
- **เปลี่ยนภายหลัง:** deploy บน **Kubernetes** แทน IIS · หน้าเว็บ mapping ทำก่อน UAT (D-78)

### D-77 service Mapping เป็น repo ที่ 4 โครงเดียวกับ Products / Orders
- repo `prjInsuranceValidationMapping` — namespace `InsuranceValidation.Mapping.*` · port 5177 · schema `mapping` · container `InsuranceValidation.Mapping[.Migrate]`
- **โครง project ต้องเหมือน 3 repo** (`src/Mapping/Mapping.{Domain,Application,Infrastructure,Api}` · `tests/Mapping.{UnitTests,IntegrationTests}` · `scripts/check|up|migrate.ps1`) — Dev 1 ทำแค่โครง **โค้ดข้างใน Dev 2 ทำ** · ความเหมือนกันคุมด้วยกฎใน `AGENTS.md` ของ repo
- ไฟล์ partner: mount share หลักครั้งเดียว (`Paths:InputRoot`) · `InputPath` ของ config = path ย่อย · วน scan เป็นหลัก (ร่าง)
- **ไม่เลือก:** พัฒนาต่อใน mapping-demo ตรง ๆ (โครงไม่ตรงมาตรฐานของอีก 3 repo)
- **ค้าง:** repo บน GitLab บริษัท · DB บริษัทของ mapping

### D-78 หน้าเว็บ mapping อยู่ใน repo Web · Angular 21 + PrimeNG 21
- หน้าเว็บ mapping ทำใน `prjInsuranceValidationWeb` (`features/mapping/`) **ก่อน UAT**
- **ห้าม:** ขึ้น `primeng` 22+ หรือใช้ version `-lts` (ต้องมี license) · `npm update` ที่ข้าม major

### D-81 พร้อม UAT 2026-11-30 · เริ่ม UAT 2026-12-01 · Kubernetes หลัก สำรองด้วย docker บน server
- **ตัดสิน (ผู้ใช้ 2026-11-19):** go / no-go จันทร์ **2026-11-30** · เริ่ม UAT อังคาร **2026-12-01** (แทน 12-14 / 12-15 ของ D-70)
- **ต้องอยู่ใน UAT วันแรก:** mapping อ่านไฟล์ MTLS → ส่งเข้า Orders + delivery log + retry · **หน้าเว็บ mapping ครบตามแบบ — ไม่ย่อ** (ผู้ใช้ 2026-11-19: Configs · Config editor ต่อ format + Program editor · Jobs ตาม `multi-format-api-web-design.md` §4) · ทุน / plan code `MTL2`
- **ไปทำระหว่าง UAT:** partner อื่นนอก MTLS (Q9) · login / ยืนยันตัวตน (ใช้ผู้ใช้คงที่ตาม `web.md`)
- **ที่รัน UAT:** Kubernetes ของบริษัทเป็นทางหลัก · ถ้าได้ cluster + Kafka ไม่ทัน **2026-11-24** → รัน docker compose บน server / VM ของบริษัทไปก่อน (Mapping ใช้ `docker-compose.yml` เดิมของ repo ได้ — project `prjinsurancevalidation` เดียวกับ Orders) แล้วย้ายขึ้น Kubernetes ระหว่าง UAT
- **ทำไม:** โค้ดส่วนใหญ่เสร็จก่อนแผน (Orders / หน้า UW 11-17 · mapping ส่งเข้า Orders ได้บนเครื่อง 11-18)
- **ผลที่ยอมรับ:** Dev 2 ไม่มีวันเผื่อ (หน้าเว็บ mapping ถึง 11-27 · 11-30 เช้าใช้แก้) — ถ้า 11-25 ช้ากว่าแผน แจ้ง Dev 1 ทันที · ถ้าใช้ docker สำรอง UAT ยังไม่ได้ทดสอบบน Kubernetes
- **ห้าม:** รับงานแทรกที่ไม่บล็อก UAT ก่อน 11-30 · ใช้ข้อมูลส่วนบุคคลจริงในไฟล์ทดสอบ

### D-83 Mapping เป็น platform กลางของทุก product — ห้าม fix contract / ปลายทาง / partner ในโค้ด (ผู้ใช้ 2026-11-20)
- ขอบเขตใน D-70 / D-81 (MTLS → `pa-order/1` → Orders) = **สิ่งที่อย่างน้อยต้องทำได้** (test case) **ไม่ใช่แบบของระบบ** · ผู้ใช้ตั้งค่าเองผ่านหน้าเว็บ
- ~~**ปลายทาง = รายการใน config ของ deployment** section `Destinations`~~ → **แทนด้วย D-85** (ด้านล่าง)
- **contract มาจากปลายทาง** มีกี่ตัวก็ได้ · ตรวจ schema แค่ JSON Schema 2020-12 + `$id` ตรง contract version · ไม่มีเงื่อนไขของ product (`insureds[]` เดิมตัดออก)
- **แปลง / ส่ง อ่านจาก profile ที่ pin ใน config version** · ส่งตาม `connectionKey` · `endpointPath` ไม่ตรง deployment = `NotConfigured` ไม่ส่ง
- **system field** (`contractVersion`, `fileJobId`, `sourceRowId`, `mappingConfigVersionId`, `outputKey`, `fileName`, `sourceRowNo`, `fileReceivedAt`) **เติมเฉพาะที่ contract ประกาศ** — ไม่มี = ไม่เติม ไม่ block (แทน "ไม่มี `fileReceivedAt` = Blocked")
- API: `GET /api/mapping/contracts` · `GET /api/mapping/contracts/{version}` (`/` ได้) · `destination-profiles` มี `endpointPath`
- หน้าเว็บ: wizard ② เลือก contract · ③ ปลายทางที่รับ contract นั้น · ห้ามเขียน "Orders" / "pa-order/1" ตายตัวในหน้าจอ
- **ApiContract** = ปลายทางตอบด้วย intake protocol แบบ Orders (`BaseResponse`, 201 / 200 replayed-replaced / 400 / 409 `DUPLICATE_SOURCE_REFERENCE`) — ตอบแบบอื่น = kind ใหม่
- **หน้าจอห้ามเลือก / แสดงค่าแทนผู้ใช้ก่อนถึงขั้นนั้น และห้ามมีค่าตั้งต้นของ partner ใด** (เช่น Excel `.xls` `cp874`, header ตัวพิมพ์ใหญ่, ตำแหน่ง fixed width สมมติ) · รายการตัวเลือกอ่านจาก `GET /capabilities` · array ทำได้หลายรายการ + `emitWhen` ต่อรายการ · Excel รับ `.xls` + `.xlsx`
- **แก้ M-21** ("phase 1 มีปลายทางเดียว") — งานใหม่ทุกชิ้นต้องคิดแบบหลาย contract / หลายปลายทาง / หลาย partner ก่อน แล้วค่อยใช้ MTLS เป็นตัวทดสอบ

### D-84 wizard: ไฟล์ & field เป็นขั้นแรก · field มี "บังคับ" (ผู้ใช้ 2026-11-20)
- wizard 5 ขั้น: ① ไฟล์ & field · ② Contract · ③ ปลายทาง · ④ Mapping & preview · ⑤ ตรวจทาน — ขั้น ① = ชื่อ / folder / รูปแบบ + ตาราง 1 แถว = 1 คอลัมน์ในไฟล์ (Header / ตำแหน่ง · Key · ชื่อที่แสดง · ชนิด · บังคับ)
- **บังคับว่าง = แถว `Blocked`** row error `RequiredFieldBlank` (stage `Source`) · ข้อมูลดิบยังเก็บ · Preview แสดงเหมือนกัน · เก็บใน `FieldsJson` ของ Source definition (`required` เฉพาะ true)
- **ชนิด = hint** ไม่ตรวจค่า · ใช้เสนอ `convert` ตอนจับคู่อัตโนมัติ
- `POST /api/mapping/inspect-file` (multipart `file` + `inputLayout`) คืน `headers` + `samples` ≤ 5 · `IInputReader.InspectAsync` ทั้ง 3 reader

### D-88 ศัพท์ inform → order ทุกชั้น · service Orders (ผู้ใช้ 2026-11-27 ตาม architect)
- **order = ใบคำขอ 1 ใบ** แทน inform ทุกชั้น · service **Informs → Orders** · GitLab / folder `prjInsuranceValidationOrders` (เปลี่ยน 2026-12-01)
- **ที่ mapping เห็น:** `POST /api/pa/orders` · contract **`pa-order/1`** (แก้ใน `/1` — ยังไม่มีผู้ใช้จริง) · field ราก **`order`** (เดิม `inform`) · `$id` `insurance-validation/pa-order/1` · คำตอบ `orderId` / `existingOrderId` (เดิม `informId` / `existingInformId`) · connection key `orders` · `GET /api/pa/orders/schema/{version}`
- **Mapping เป็น platform กลาง (D-83):** ชื่อของตัวเองใช้ชื่อกลาง `DestinationRecordId` / `ExistingDestinationRecordId` (ไม่ใช่ `OrderId`) · prefix `order.` ในตัวแปลง + อ่าน `orderId` จากคำตอบ ผูกกับ contract นี้
- **ไม่รับชื่อเก่าคู่กัน** — deploy Orders + Mapping + Web พร้อมกันรอบเดียว · คำไทยบนหน้าจอ "ใบคำขอ" คงเดิม
- **ห้าม:** ใช้ inform / informs ในงานใหม่ (ยกเว้นชื่อ repo และของ motor) · เอกสารก่อนวันนี้ที่ยังเขียน inform อ่านเป็น order

### D-91 ไฟล์ของ Mapping อยู่บน share ทั้งหมด · สำเนาอยู่ใน folder ของ partner (ผู้ใช้ 2026-12-04)
- mount share ครั้งเดียวที่ `Paths:InputRoot` (ค่าเริ่มต้น `/data/files`) · ตัด `Paths:SnapshotRoot` / `Paths:ArchiveRoot`
- สำเนาและไฟล์เก็บถาวรอยู่ใน `<partner>/Snapshot` / `<partner>/Archive` เป็นไฟล์ชั้นเดียว `<รหัสงาน>_<hash>.bin`
- รับเฉพาะไฟล์ใน folder ของ partner ตรง ๆ · แอปไม่สร้าง folder บน share (สิทธิ์ folder ของบริษัทให้ทีละ folder ไม่สืบทอด)
- แทนวิธีเก็บไฟล์ใน D-77 · อยู่ใน Mapping 0.2.0

### D-95 ไฟล์ที่รับเสร็จเหลือเฉพาะใน `Archive` ชื่อเดิม · ต้นฉบับและ snapshot ถูกลบ (ผู้ใช้ 2026-12-21)
- เก็บเข้า `Archive` สำเร็จ → ลบต้นฉบับใน folder partner และสำเนาใน `Snapshot` · `Archive` ใช้ชื่อ + นามสกุลเดิมของ partner (ชื่อซ้ำเนื้อหาต่าง → `<ชื่อเดิม>_<รหัสงาน 8 ตัวท้าย>.<นามสกุล>`)
- ลบต้นฉบับไม่ได้ → งานรอลองใหม่ `SourceRemovalFailed` ไม่นำเข้าซ้ำ · ต้นฉบับถูกเขียนทับระหว่างทำงาน → ไม่ลบ `RecoveryRequired` · ต้นฉบับหายไปเองก่อน → ถือว่าเสร็จ
- วางไฟล์เดิมซ้ำ → ไม่นำเข้าอีก ไฟล์ค้างใน folder · service account ต้องมีสิทธิ์ลบที่ folder partner · แก้ D-91 ข้อชื่อ `.bin` + "ไม่ลบไฟล์ partner" · อยู่ใน Mapping 0.5.0

## 6. คำถามที่ต้องตกลงตอน kickoff (2026-11-16)

ยังไม่มีคำตอบ — ตกลงแล้ว Dev 1 จะลงเป็น `D-xx` ที่ไฟล์นี้ · ข้อที่เป็นเรื่องภายใน mapping Dev 2 บันทึกเป็น `M-xx` ใน `plan.md`

1. **ผลลัพธ์ของ mapping** — สร้าง JSON ตาม contract `pa-order/1` ตรง ๆ หรือเขียนตาราง normalized แบนก่อนแล้วแปลง? (contract เป็น JSON ซ้อน: ผู้เอาประกัน `insureds[]` + ผู้รับประโยชน์ — ไม่ใช่แถวแบน)
2. **การแปลงค่าเขียนแบบไหน** — ใช้ Transformation Program ของ demo (Phase 19) หรือโค้ดเฉพาะ MTLS ไปก่อน
3. **รูปแบบไฟล์ MTLS** ที่อ่านจริง
4. **เติมทายาทตามกฎหมาย** (BR-035) อยู่ตรงไหนของ config mapping ของ MTLS
5. **ค่าคงที่ของ MTLS** (`MTLSPA` / `MTL2` / `74000490` / `FILE` / `PRIMARY`) + แปลง `P` / `C` — เก็บที่ไหน
6. **idempotency key** + `sourceRowNo` (ลำดับแถว หรือ `nSeq` ในไฟล์) · ความขนานตอนส่ง + จัดการ `429` / `409` / `400`
7. **delivery log** — เก็บอะไร ใครดู (ยอดแถวที่ส่งไม่สำเร็จดูที่ mapping)
8. **ขอบเขตหน้าเว็บ mapping** — ตั้งค่า mapping / ดูผลการส่ง แค่ไหน
9. **Kafka topic ของ mapping** (ถ้าใช้) ที่ต้องขอบริษัท · การรันบน Kubernetes (อ่าน folder บน share, worker ทำงานตลอด)

### D-85 ผู้ใช้สร้าง contract เองบนหน้าเว็บ · deployment ตั้งแค่ `Connections` (ผู้ใช้ 2026-11-23 — แทนข้อ "ปลายทาง = รายการใน config" ของ D-83)
- เหตุ: ล้าง DB แล้วหน้า Contract ยังมี `pa-order/1` (มาจาก `Destinations` ใน `appsettings.Local.json` + `GET /contracts` ดึง schema เอง) — ระบบกลางต้องเริ่มว่าง ผู้ใช้สร้างเอง
- **deployment:** section `Connections[]` = `Key` · `BaseUrl` · `TimeoutSeconds` · `MaxResponseBytes` (auth ภายหลัง) · env `Connections__0__BaseUrl` · Local: `orders` → `http://localhost:5176` · docker: `http://orders:8080`
- **หน้า Contract › "สร้าง contract":** ชื่อ contract (= contract version, ห้ามซ้ำ, เปลี่ยนไม่ได้) · ช่องทางเชื่อมต่อ (เลือกจาก `Connections`) · path ที่ส่ง (POST) · **schema** · เหตุผล
- **schema กำหนดใน Mapping — ไม่มี path ของ schema / ไม่ดึงจากปลายทาง** (แก้ 11-23: ผู้ใช้ไม่รู้ path · legacy ไม่มี endpoint schema): วางตัวอย่าง JSON → ตาราง field + ติ๊กบังคับ → สร้าง JSON Schema 2020-12 (`$id` = ชื่อ) · หรืออัปโหลดไฟล์ JSON Schema · API รับ `schema` เป็น JSON ตรวจแบบทั่วไป · ไม่ผ่าน = ไม่บันทึก
- **หน้าเว็บ (แก้รอบ 2):** `/mapping/contracts/new` · `/mapping/contracts/edit?version=…` · **ตาราง field** (Path · ชนิด · บังคับ · ว่างได้ · ค่าที่ยอมรับ · คำอธิบาย · `.` คั่นชั้น · `[]` = รายการ) → สร้าง JSON Schema · ชนิด `text` / `integer` / `number` / `boolean` / `date` / `datetime` · เติมตารางจากตัวอย่าง JSON หรือไฟล์ JSON Schema · ไฟล์ที่ไม่แก้ตาราง = เก็บตามเดิม · `GET /api/mapping/contract-schemas/{name}?revision=n`
- **1 contract = 1 ปลายทาง** สร้างพร้อมกัน
- **เมนู "ปลายทาง" เมนูเดียว** (แก้ 11-24): ปลายทาง = contract + ช่องทางเชื่อมต่อ + path ที่ส่ง · ไม่มีหน้า Contract / ปลายทาง แยก (`/mapping/destination-profiles` redirect ไป `/mapping/contracts`) · wizard 3 ขั้น: ① ไฟล์ & field · ② ปลายทาง & mapping (เลือกปลายทางหัวขั้น · เปลี่ยนแล้วค่าของ path ที่ชื่อตรงกันยังอยู่) · ③ ตรวจทาน · "ส่งไปที่" ในขั้น ② = เลือกชนิดก่อน (เปิดแค่ API) แล้ว dropdown ค้นหาได้ (ชื่อ / path / ช่องทาง) · backend ไม่เปลี่ยน · ปลายทางแบบ table รอคำตอบว่าระบบ legacy คืออะไร แล้วค่อยเพิ่มชนิดปลายทาง (kind) · หน้าสร้างปลายทางแสดงการ์ด 3 ชนิด: ส่งเข้า API (`ApiContract`, ใช้ได้) · บันทึกลงตารางของระบบอื่น (`DatabaseTable`) · ตารางของ Mapping (`LegacyTable`) — 2 ตัวหลังปิดไว้ · ไม่เอา `JsonFile`
- **แก้ได้ = รุ่นใหม่** (แก้ช่องทาง / path ที่ส่ง / schema · ไม่มีปุ่มดึง schema) · รุ่น = snapshot schema + ปลายทาง (`profile_key` = ชื่อ contract, `profile_version` = เลขรุ่น) · config version ผูกรุ่นเดิม · wizard ใช้รุ่นล่าสุด · ไม่มีอะไรเปลี่ยน = ไม่สร้างรุ่น
- **ลบได้เมื่อไม่มี config version ใช้รุ่นใด** (ซ่อน) · สร้างชื่อเดิมใหม่ = รุ่นถัดไป
- **Mapping ไม่เรียกปลายทางเรื่อง schema** — ช่องทางใช้ตอนส่งเท่านั้น · DB ใหม่ = หน้า Contract ว่าง
- **hash ของปลายทางไม่รวม `BaseUrl`** — ส่งจริงหา `BaseUrl` จาก `Connections` ด้วย key ที่ pin · ไม่มี key = `NotConfigured`
- ทดสอบ MTLS: ผู้ใช้สร้าง `pa-order/1` เองจากหน้าเว็บ (connection `orders`, ส่ง `/api/pa/orders`, อัปโหลดไฟล์ `pa-order-1.schema.json` ของ Orders)
- ยอมรับ: schema อาจไม่ตรงปลายทางจริง → รู้ตอนส่ง (400 → `ContractRejected`) · legacy (ยังไม่รู้ระบบ) = ชนิดปลายทางใหม่ภายหลัง

### D-86 Mapping Profile: หัวชุดก่อน · ร่างเก็บที่ server แก้ทุกขั้นได้จน activate · badge ตรวจข้ามขั้น · ตารางต้นทางสร้างตอน activate ครั้งแรก (ผู้ใช้ 2026-11-24)
- **"Mapping Profile" แทน "Config" ทั้งระบบ** (คำที่ผู้ใช้เห็น) · DB / API ยังชื่อ `mapping_configs`
- สร้างหัวชุด (modal ถาม**ชื่อ**อย่างเดียว · ห้ามซ้ำ — แก้ 11-24) → profile สถานะ "ร่าง" ทันที · folder ใส่ในขั้น ① ("" จนกว่าจะใส่ · activate ไม่ได้) · ชื่อ / folder แก้ได้จนกว่าจะ activate (`PUT /mapping-configs/{id}`) · ลบร่าง = ซ่อน (`deleted_at`) · ร่างของทุกขั้นเก็บที่ **server** (บันทึกเมื่อเปลี่ยนขั้น + ปุ่ม "บันทึกร่าง") · เปิดทำต่อ / คนอื่นทำต่อได้
- แก้ขั้นไหนก็ได้ (① ไฟล์ & field · ② ปลายทาง & mapping · ③ ตรวจทาน) · **badge** จำนวนจุดที่ต้องแก้: ค่าที่ map ใช้ field ที่ถูกลบ / เปลี่ยน key · field บังคับยังไม่ map · เปลี่ยนปลายทางแล้ว path หาย · (field ใหม่ยังไม่ใช้ = แจ้งเฉย ๆ) · มี badge = บันทึก / activate ไม่ได้
- **ตารางต้นทาง (`CREATE TABLE`) สร้างตอน activate ครั้งแรกเท่านั้น** — ก่อนนั้นเก็บแค่รายการ field แก้ / ลบ / เปลี่ยน key ได้ · Preview / validate ใช้ field จากร่าง · บันทึก version ก่อน activate ได้ (pin รุ่น field) · activate version ที่ pin รุ่น field เก่า = ไม่ให้ · หลัง activate = field เพิ่มได้อย่างเดียว (M-17)
- ลบ profile ที่ยังไม่เคย activate ได้ (รวมร่างแบบเดิมที่มีตารางว่าง) · ไม่แปลงร่างเก่า
- งานฝั่ง API ดู `plan.md` §5 **Q12**

### D-87 ขั้น ② ตั้งค่าตามปลายทาง (target-first) · แผงคอลัมน์ต้นทางไว้ดูอย่างเดียว (ผู้ใช้ 2026-11-26)
- ขั้น ② เป็น**ต้นไม้ของ contract** ไล่ทีละช่องปลายทาง แต่ละแถวบอกว่าค่ามาจากไหน (`← full_name` · `= "MTLS"` · ยังไม่จับคู่) · ช่องไม่บังคับที่ยังว่าง = ตัวจาง · ตัวกรอง ทั้งหมด / ยังไม่จับคู่ / ต้องแก้
- แก้ช่อง = **dialog ทีละช่องปลายทาง** ([ยกเลิก] [ตกลง] — เปลี่ยนจากกางในแถว 11-26) · Preview = แผงข้างขวาเปิดจากปุ่ม Preview · เลือกคอลัมน์ `[คอลัมน์ ▾] [ชื่อ ▾]` · ปุ่ม [จับคู่ตามชื่อคอลัมน์] เติมเฉพาะช่องว่าง
- หัวรายการ = "ส่งเมื่อมีเงื่อนไข" + ลบรายการ · หัว array = [+ รายการ] · "ส่งแถวไหนบ้าง" (`sourceWhen`) ที่หัวต้นไม้
- แผงคอลัมน์ต้นทาง (ซ้าย) ดูอย่างเดียว: กดคอลัมน์ = ไฮไลต์ + กาง + เลื่อนไปช่องที่ใช้ · ไม่มีลากวางใน phase 1
- เหตุผล: ปลายทาง 41 ช่อง vs คอลัมน์ 19 · 1 ช่อง = 1 สูตร แต่ 1 คอลัมน์ไปได้หลายช่อง · ค่าคงที่ / ค่าหลายคอลัมน์ / เงื่อนไขรายการ ไม่มีที่อยู่ชัดในแบบตามคอลัมน์ · ระบบ mapping ทั่วไปตั้งค่าที่ช่องปลายทาง
- **ข้อมูล / program / Mapping API ไม่เปลี่ยน** · modal การ์ดตามคอลัมน์ + ปุ่ม "ค่าอื่น" ถูกเอาออก — ดู `plan.md` §5 **Q13**
