[English](Lift-Assisted-Auto-Connect) · [Deutsch](de-Lift-Assisted-Auto-Connect) · [Español](es-Lift-Assisted-Auto-Connect) · [Français](fr-Lift-Assisted-Auto-Connect) · [Italiano](it-Lift-Assisted-Auto-Connect) · [日本語](ja-Lift-Assisted-Auto-Connect) · [한국어](ko-Lift-Assisted-Auto-Connect) · [Polski](pl-Lift-Assisted-Auto-Connect) · [Português (Brasil)](pt-BR-Lift-Assisted-Auto-Connect) · [Русский](ru-Lift-Assisted-Auto-Connect) · [Türkçe](tr-Lift-Assisted-Auto-Connect) · [简体中文](zh-Hans-Lift-Assisted-Auto-Connect) · [繁體中文](zh-Hant-Lift-Assisted-Auto-Connect) · [Български](bg-Lift-Assisted-Auto-Connect) · [Magyar](hu-Lift-Assisted-Auto-Connect) · [Norsk](no-Lift-Assisted-Auto-Connect) · [Українська](uk-Lift-Assisted-Auto-Connect) · [Tiếng Việt](vi-Lift-Assisted-Auto-Connect) · [العربية](ar-Lift-Assisted-Auto-Connect) · [فارسی](fa-Lift-Assisted-Auto-Connect) · [ไทย](th-Lift-Assisted-Auto-Connect)

> ภาพหน้าจอที่ใช้ร่วมกันแสดงอินเทอร์เฟซภาษาอังกฤษ

# เชื่อมต่ออัตโนมัติด้วยลิฟต์ลำเลียง

ใช้ลิฟต์เมื่อเครื่องแยกหรือรวมอยู่สูง/ต่ำกว่าช่องเครื่อง Smart ใช้ลิฟต์รับส่วนต่างและให้สายพานเครื่องอยู่ระดับเดียว

| ตัวเลือกเชื่อมโรงงาน | ผล |
|---|---|
| **สายพานเท่านั้น** | แนวสายพานปกติ ค่าเริ่มต้น |
| **ลิฟต์ลำเลียงที่เครื่องแยกสายพาน** | ลิฟต์ข้างเครื่องแยก/รวม มีสายราบไปเครื่อง |
| **ลิฟต์ที่อาคาร** | ลิฟต์ข้างอาคาร มีสายราบจากอุปกรณ์กระจาย |

## ตัวอย่าง: แนวรับเครื่องประกอบขนาดใหญ่

1. วางแถวเครื่องประกอบขนาดใหญ่ เลือกเครื่องแยกที่เข้ากัน
2. เปิด **K → การปรับขนาด** และเชื่อมสายพานอัตโนมัติ
3. ใน**เชื่อมโรงงาน**เลือกตำแหน่งลิฟต์
4. ใช้จำนวนกริด ระยะ สลับ และ Z จัดเครื่องแยกตามความสูงและระยะที่ต้องการ
5. ตรวจลิฟต์ทุกตัว สายราบ ลูกศร และวัสดุรวมก่อนสร้าง

ตัวเลือกใช้กับผังเครื่องรวม/ส่งออกที่เข้ากันได้ กฎเลือกช่องเดิมตัดสินว่าช่องไหนใช้ได้ การเลือกตำแหน่งลิฟต์ไม่ได้สั่งต่อทุกช่องใกล้เคียง

จุดต่อโดยตรงเดิมที่เข้ากันไม่สร้างสายพานเกินและไม่คิดวัสดุ นอกนั้นจ่ายสายพานและลิฟต์ใหม่ การปลดล็อก การยึด รูปทรง และวัสดุยังจำกัด เส้นทางไม่ปลอดภัยไม่ใช่สิทธิข้ามกฎ

ค่าเริ่มต้นอยู่ที่เชื่อมสายพานอัตโนมัติ ค่าครั้งนี้เปลี่ยนสดในแผง ดู[เชื่อมต่ออัตโนมัติ](th-Auto-Connect) [อ้างอิงการตั้งค่า](th-Settings-Reference) และ[กริดลิฟต์ลำเลียง](th-Conveyor-Lift-Grids)

## การควบคุมและผลตอบรับ

ตำแหน่งลิฟต์เป็นตัวเลือกแผงหรือม็อด ไม่ใช่โหมดล้อ ใช้ **K → การปรับขนาด → เชื่อมโรงงาน**กับตัวอย่างปัจจุบัน หรือเชื่อมสายพานในค่าม็อดสำหรับเริ่มต้น จัดกริดผ่านแผงหรือล้อ/เลข[ขยาย](th-Grid-Scaling)และ[แปลงรูปแบบ](th-Transforms) `U` เปิดตั้งค่าบนอุปกรณ์กระจายที่เข้ากัน

HUD แสดงกริดและรูปแบบ ตัวอย่างโลกต้องเห็นสายพาน ลิฟต์ ลูกศร และต้นทุนครบก่อนสร้าง อย่าคิดว่าแนวลิฟต์ถูกต้องจากเครื่องแยกที่ลอยอย่างเดียว

## เปรียบเทียบตำแหน่งลิฟต์

ภาพด้านข้างที่ใช้มุมตรงกันนี้แสดงเครื่องผลิตสองเครื่องชุดเดียวกันและกริดตัวแยกที่ยกสูง ส่วนสีฟ้าคือการเชื่อมต่อที่เสนอ ส่วนเครื่องจักรสร้างไว้แล้ว

![ลิฟต์ฝั่งอาคาร: ลิฟต์แนวตั้งข้างช่องรับของเครื่องผลิต พร้อมสายพานแนวนอนจากตัวแยกที่ยกสูง](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

**ลิฟต์ฝั่งอาคาร:** ลิฟต์อยู่ข้างช่องรับของเครื่องผลิต สายพานแนวนอนเชื่อมจากตัวแยกที่ยกสูงไปยังส่วนบนของลิฟต์

![ลิฟต์ฝั่งตัวกระจาย: ลิฟต์แนวตั้งใต้ตัวแยก พร้อมสายพานแนวนอนระดับล่างไปยังช่องรับของเครื่องผลิต](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-distributor-side.png)

**ลิฟต์ฝั่งตัวกระจาย:** ลิฟต์อยู่ใต้ตัวแยก การเชื่อมต่อแนวนอนไปยังเครื่องจักรอยู่ที่ระดับช่องรับซึ่งต่ำกว่า ทั้งหมดนี้ยังเป็นภาพตัวอย่างที่ไม่ได้สร้าง ตรวจสอบยอดวัสดุทั้งหมดก่อนก่อสร้าง


---

_อัปเดตล่าสุด: 2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0 (ร่างเผยแพร่)_

---

<!-- localized-navigation -->

**Smart!**

[หน้าหลัก](th-Home) · [เริ่มต้นอย่างรวดเร็ว](th-Quick-Start) · [วิดีโอและบทสอน](th-Videos-and-Tutorials) · [การควบคุม](th-Controls) · [คอนโทรลเลอร์และ Steam Deck](th-Controller-and-Steam-Deck) · [แผง Smart และ HUD](th-Smart-Panel-and-HUD) · [คำถามที่พบบ่อย](th-FAQ) · [แกลเลอรีคุณสมบัติ](th-Feature-Gallery) · [แกลเลอรีสิ่งปลูกสร้าง](th-Buildable-Gallery)

**คุณสมบัติ**

[ตัวช่วย Smart](th-Smart-Assistance) · [ขยายกริด](th-Grid-Scaling) · [การแปลงรูปแบบ](th-Transforms) · [เชื่อมต่ออัตโนมัติ](th-Auto-Connect) · [เชื่อมต่ออัตโนมัติด้วยลิฟต์ลำเลียง](th-Lift-Assisted-Auto-Connect) · [กริดลิฟต์ลำเลียง](th-Conveyor-Lift-Grids) · [เครื่องสูบน้ำ](th-Water-Extractors) · [พิมพ์เขียว](th-Blueprints) · [ต่อขยาย](th-Extend) · [เดินแนว Smart](th-Smart-Walking) · [กู้คืน Smart](th-Smart-Restore) · [อัปเกรด Smart](th-Smart-Upgrade) · [รื้อถอน Smart](th-Smart-Dismantle) · [Smart Camera](th-Smart-Camera) · [รวมกล้องสำหรับผู้สร้างม็อด](th-Smart-Camera-Integration)

**อ้างอิง**

[อภิธานศัพท์](th-Glossary) · [สิ่งปลูกสร้างที่รองรับ](th-Supported-Buildings) · [อ้างอิงการตั้งค่า](th-Settings-Reference) · [ความเข้ากันได้และผู้เล่นหลายคน](th-Compatibility-and-Multiplayer) · [คำถามที่พบบ่อย](th-FAQ) · [ประวัติและเครดิต](th-History-and-Credits) · [สนับสนุนการพัฒนา](th-Support-Development) · [แก้ไขปัญหา](th-Troubleshooting) · [รายการภาพหน้าจอ](th-Screenshot-Checklist)
