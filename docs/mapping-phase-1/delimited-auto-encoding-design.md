---
title: Encoding อัตโนมัติสำหรับ Delimited
status: approved
last_updated: 2026-12-02
---

# Encoding อัตโนมัติสำหรับ Delimited

ผู้ใช้ยืนยัน 2026-12-02 ให้เพิ่มตัวเลือก `อัตโนมัติ` ใน Encoding ของ Delimited ตาม M-50 โดยใช้งานได้แม้ไม่ได้อัปโหลดไฟล์ตัวอย่าง; ยังคงรูปแบบไฟล์/ตัวคั่น/header ตาม M-48 และแนวทาง platform ของ D-83

## การตั้งค่า

- Delimited ที่เลือกใหม่ใช้ `encoding: "auto"`; ตัวเลือกมี อัตโนมัติ, UTF-8 — รูปแบบทั่วไป และ Windows-874 — ภาษาไทยรุ่นเก่า
- config เดิมที่ระบุ Encoding เองเก็บค่าเดิม; เมื่อเลือกเอง ระบบใช้ Encoding นั้นโดยไม่เปลี่ยนอัตโนมัติ
- Excel / Fixed-width ใช้การตั้งค่าเดิม; เมื่อเปลี่ยนจาก Delimited ที่เป็น Auto ไป format อื่นให้กลับไป UTF-8
- หน้า Web ส่งค่า `auto` ให้ API และเก็บค่านี้ต่อไปหลังอ่านตัวอย่าง ไม่เปลี่ยน config เป็น Encoding ของตัวอย่าง เพราะไฟล์ถัดไปอาจใช้ Encoding ต่างกัน

ตัวอย่าง config สมมติ:

```json
{
  "kind": "Delimited",
  "extension": ".txt",
  "encoding": "auto",
  "delimiter": "|",
  "hasHeader": true,
  "fields": [
    { "key": "reference", "header": "reference" },
    { "key": "amount", "header": "amount" },
    { "key": "note", "header": "note" }
  ]
}
```

## วิธีอ่าน

1. อ่าน bytes ทั้งไฟล์ภายใต้ขีดจำกัดขนาดเดิม ก่อนแปลงเป็น Source records
2. หากมี BOM (เครื่องหมายระบุ Encoding ที่ต้นไฟล์) ใช้ UTF-8 / UTF-16 LE/BE / UTF-32 LE/BE ตาม BOM โดยตรวจ bytes ผิดรูปแบบอย่างเข้มงวด; BOM ที่ระบุรูปแบบแล้วแต่เนื้อหาเสียให้ `InvalidEncoding` โดยไม่ลองอ่านเป็นภาษาไทยแทน
3. หากไม่มี BOM ลอง UTF-8 แบบเข้มงวดทั้งไฟล์; เฉพาะกรณีแปลง bytes ไม่ได้จึงลอง Windows-874 (`cp874`) ทั้งไฟล์
4. จากนั้นใช้ parser ตัวคั่น/quote/header/ขีดจำกัดเดิม; ข้อผิดพลาดโครงสร้างไฟล์ไม่ทำให้ลอง Encoding ใหม่
5. inspect / preview / import ใช้ `DelimitedInputReader` เดียวกัน; การจำกัดตัวอย่าง 5/50 records เกิดหลังอ่าน Encoding ครบทั้งไฟล์

ตัวอย่างข้อมูลสมมติที่เขียนได้ทั้ง UTF-8 และ cp874:

```text
reference|amount|note
R001|000180|สมมติ
```

ทั้งสองแบบต้องอ่านได้เป็น `{ "reference": "R001", "amount": "000180", "note": "สมมติ" }` โดยคงข้อความดิบและเลขศูนย์นำหน้า; ไม่อ้างอิง fixture ที่มีข้อมูลบุคคลจริง

## การนำเข้าจริงและ retry

`FileImportService` ใช้ Input Layout ที่ pin อยู่กับ File Job และอ่าน snapshot ก่อนเริ่มเขียน Source ตาม flow เดิม; Auto เป็นนโยบายเลือก Encoding ภายในตัวอ่าน ไม่เปลี่ยน config รุ่นที่ pin ไว้หรือเพิ่ม migration/metadata ของ File Job ในงานนี้

การ retry ของ snapshot bytes เดิมและนโยบาย Auto เดิมต้องให้ข้อความเดิมและไม่เพิ่มแถว/งานซ้ำตามกลไกนำเข้าเดิม; ทดสอบทั้ง UTF-8/cp874 โดยไม่ผ่านขั้นอัปโหลดตัวอย่าง

## ข้อความและการทดสอบ

หน้า Web อธิบายว่าระบบเลือก Encoding เมื่ออ่านไฟล์ตัวอย่างหรือรับไฟล์จริง และให้ตรวจตัวอย่างภาษาไทย; ผู้ใช้ยังเลือก Encoding เองได้เมื่อไฟล์อ่านผ่านแต่แสดงตัวอักษรไม่ถูกต้อง

ตรวจ reader ด้วยข้อมูลสมมติทั้ง BOM/ไม่มี BOM/UTF-8/cp874/bytes เสีย/ข้อมูลผิดรูปแบบ/ขีดจำกัด และกรณี Encoding ต่างกันหลัง records ที่ใช้เป็นตัวอย่าง; ตรวจ validate/preview API ให้รับ `auto` เฉพาะ Delimited; ตรวจการนำเข้าจริงกับ PostgreSQL และการ retry; ตรวจ Web default/options/ค่า config เดิม/การสลับ format/การส่ง `auto` ตอน inspect

## หลักฐานการทำงาน 2026-12-02

- Web build ผ่าน และ tests 164/164; browser QA 1440 px ด้วย API จำลองผ่าน Auto/manual/สลับ format/serialized layout; ปิดบริการ QA แล้วโดยคง Web/API ของผู้ใช้ในสถานะหยุด
- Mapping Release build ผ่าน; reader/API/regression ที่เกี่ยวข้อง 31/31, import 11/11, unit 39/39; ใช้ test files `DelimitedInputReaderTests.cs`, `MappingPreviewApiTests.cs`, `DelimitedFileImportTests.cs` ตามโครง repo เดิม
- PostgreSQL integration ยืนยัน config/version เดียวอ่าน UTF-8 และ cp874 คนละไฟล์ได้โดยไม่ใช้ sample, ค่า raw ตรงและ retry ไม่เพิ่มแถว/งานซ้ำ; malformed file ถูก Blocked ก่อนเริ่มเขียน Source
- ไม่ใช้ไฟล์จริงของ partner เป็น fixture; ตอน commit รัน `scripts/test-e2e.ps1 -OrdersSource ../prjinsurancevalidationinforms -Gate` กับ clean Orders `origin/develop` ล่าสุด **`db41b71917257cbf7a07c8a410eb4ee1ecb947f1`** โดย build images `m44-db41b7191725` ใหม่ ไม่ใช้ `-NoBuild`; Release build, unit **39/39**, integration **197/197** รวม external E2E **9/9** ไม่มี skip และ EF model ตรง migration
- Full MTLS E2E ยืนยัน Source/outputs/delivered/dispatched **2,556** เท่ากันและ cancelled **3**; source Mapping **`c00ff39`** / Web **`cea873a`** (พร้อม label **`bc26383`**) commit/push `origin/develop` แล้ว; transcript และ TRX อ้างใน `plan.md` §1
- ก่อน gate ย้าย Docker disk ไป `D:\DockerData\disk` หลังผู้ใช้อนุญาตและตรวจ SHA-256 สำเนาตรงต้นฉบับ; เก็บ offline backup ไว้ ไม่ reset volumes; จบงาน Web/API :4200/:5177 ยังคงหยุด
