# Portfolio Index — army0013

ศูนย์รวมผลงาน, งานทดลอง (labs), โน้ต (notes) และงานลูกค้า (client – private)

แนวทางจัด repo ของบัญชีนี้: **1 repo = 1 งาน**  
Naming: `<tier>-<lang>-<project>` โดย tier = `portfolio | lab | client | notes`

---

## How to read this page
- **Portfolio** = งานที่พร้อมโชว์ (มักเป็น Public)
- **Labs** = งานทดลอง/POC (Public/Private ได้)
- **Notes** = โน้ต/คู่มือ/สรุปความรู้ (Public ได้)
- **Client** = งานลูกค้า (Private เป็นค่าเริ่มต้น)

> Tip: แต่ละรายการควรมี “คำอธิบาย 1 บรรทัด + ลิงก์ repo”

---

## Web APIs (Backend)
> ส่วนใหญ่: **ASP.NET Core Web API** และในอนาคตอาจมี **Spring Boot**

### Portfolio
- _ใส่ลิงก์ repo_ — (dotnet) _คำอธิบายสั้น_

### Labs
- _ใส่ลิงก์ repo_ — (dotnet) _ทดลอง/POC_

---

## Background Jobs / Workers / Services
> เช่น .NET Worker Service, scheduler, queue consumer, batch job

### Portfolio
- _ใส่ลิงก์ repo_ — (dotnet/python) _คำอธิบายสั้น_

### Labs
- _ใส่ลิงก์ repo_ — (dotnet) _ทดลอง pattern_

---

## Data / ETL / Automation
> Python scripts, data pipeline ขนาดเล็ก, automation tools

### Portfolio
- _ใส่ลิงก์ repo_ — (python) _คำอธิบายสั้น_

### Labs
- _ใส่ลิงก์ repo_ — (python) _ทดลอง library/แนวทาง_

---

## CLI / Tools / Libraries
> เครื่องมือเล็ก ๆ ใช้ซ้ำได้, utilities, shared libs

### Portfolio
- _ใส่ลิงก์ repo_ — (dotnet/python) _คำอธิบายสั้น_

### Labs
- _ใส่ลิงก์ repo_ — (python) _ทดลอง cli_

---

## Notes / Playbooks
> โน้ตสรุปความรู้, how-to, checklist, migration notes (ไม่อิงโค้ดลูกค้า)

- _ใส่ลิงก์ repo_ — `notes-dotnet-...` _หัวข้อ_
- _ใส่ลิงก์ repo_ — `notes-python-...` _หัวข้อ_
- _ใส่ลิงก์ repo_ — `notes-java-...` _หัวข้อ_

---

## Client (Private)
> ง��นลูกค้า/part-time เก็บเป็น **Private** เป็นค่าเริ่มต้น  
> หน้านี้สามารถ “ไม่ใส่รายละเอียด” หรือใส่แค่คำอธิบายกว้าง ๆ (ไม่เปิดเผยลูกค้า/ข้อมูล)

- `client-...` — Private

---

## Standards (ใช้กับทุก repo)
### Minimum README structure
ทุก repo ควรมี:
- What it is / Purpose
- Tech stack
- How to run
- How to test
- (Optional) Architecture / Trade-offs / Roadmap

### Topics guideline
ติด topics อย่างน้อย 3–6 อัน:
- tier: `portfolio|lab|client|notes`
- language: `dotnet|python|java` (+ `csharp`, `aspnetcore`, `spring-boot`)
- type: `webapi|etl|cli|worker|testing`
