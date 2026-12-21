# SCH Accounting — ไฟล์ติดตั้งระบบรายงานบัญชี

repo นี้เก็บเฉพาะไฟล์สำหรับติดตั้งและอัปเดตโปรแกรม (ซอร์สโค้ดอยู่ที่ [ittchie/sch-accounting](https://github.com/ittchie/sch-accounting))

**โหลดเวอร์ชันล่าสุด:**

- Windows: [report-app.exe](https://github.com/ittchie/sch-accounting-releases/releases/latest/download/report-app.exe)
- Mac: [report-app-mac.zip](https://github.com/ittchie/sch-accounting-releases/releases/latest/download/report-app-mac.zip)

เครื่องที่ใช้งาน **ไม่ต้องลง** Node, Go หรือ Oracle Client — โปรแกรมไฟล์เดียวมีหน้าเว็บและ API อยู่ในตัว

## สิ่งที่ต้องเตรียม

1. ไฟล์ `config.json` ที่ได้รับจากฝ่ายไอที (มีค่าเชื่อมต่อฐานข้อมูลอยู่ข้างใน — **ห้ามส่งต่อให้คนอื่น**)
2. เครื่องต้องต่อเครือข่ายที่เข้าถึงเซิร์ฟเวอร์ฐานข้อมูลได้ (LAN เดียวกัน หรือ VPN)

## ติดตั้งบน Windows (Windows 10/11)

1. ดาวน์โหลด `report-app.exe`
2. วาง `report-app.exe` และ `config.json` ไว้ในโฟลเดอร์เดียวกัน
3. ดับเบิลคลิก `report-app.exe` แล้ว browser จะเปิด `http://localhost:5555` ให้เอง
4. ไอคอนมุมขวาล่าง: คลิกซ้ายเปิดรายงาน / คลิกขวาดูสถานะหรือปิดโปรแกรม

## ติดตั้งบน Mac (macOS 11+)

1. ดาวน์โหลด `report-app-mac.zip` แล้วแตกไฟล์
2. ลาก `SCH Accounting` ไปไว้ใน Applications
3. เปิดครั้งแรก macOS จะบล็อกเพราะไม่ได้เซ็นชื่อกับ Apple: ไปที่ **System Settings > Privacy & Security** แล้วกด **Open Anyway**
4. ครั้งแรกจะมีหน้าต่างให้เลือกไฟล์ `config.json` (ที่ได้รับจากฝ่ายไอที) โปรแกรมจะจำไว้เอง — ถ้า macOS ถามสิทธิ์เปิดโฟลเดอร์ให้กด Allow แล้วลบไฟล์ต้นฉบับทิ้งได้
5. macOS 15+ จะถามเรื่องอุปกรณ์ใน local network ให้กด **Allow** ไม่งั้นต่อฐานข้อมูลไม่ได้
6. คลิกไอคอนบนแถบเมนูเพื่อเปิดรายงาน ดูสถานะ หรือปิดโปรแกรม (ถ้าเปิดอยู่แล้ว ดับเบิลคลิกซ้ำจะไม่เปิด browser ให้ — ใช้ไอคอนแทน)

`config.json` ที่โปรแกรมจำไว้กับไฟล์ log อยู่ที่ `~/Library/Application Support/sch-accounting`
ถ้าต้องเปลี่ยน config ให้ลบ `config.json` เดิมในโฟลเดอร์นั้นแล้วเปิดโปรแกรมใหม่

## การอัปเดต

เมื่อมีเวอร์ชันใหม่ หน้าเว็บจะมีปุ่ม "อัปเดตตอนนี้" ให้กดเอง (ไม่ต้องดาวน์โหลดใหม่)

หรืออัปเดตเอง: ปิดโปรแกรม แล้วเอาไฟล์ใหม่ (`report-app.exe` / `SCH Accounting`) วางทับตัวเดิม โดยเก็บ `config.json` ไว้เหมือนเดิม

## แก้ปัญหา

- ดูไฟล์ `report-app.log` ข้างโปรแกรม (Windows) หรือใน `~/Library/Application Support/sch-accounting` (Mac)
- เปิดหน้าเว็บแล้วขึ้นฐานข้อมูลไม่พร้อมใช้งาน: ตรวจว่าเครื่องเข้าถึงเซิร์ฟเวอร์ฐานข้อมูลได้ และ `config.json` ถูกต้อง

## สำหรับผู้ดูแลระบบ

วิธีปล่อยเวอร์ชันใหม่ (build, เซ็น `update.json`, อัปโหลด) และเรื่องคีย์เซ็น release ดูที่ [README ของ repo หลัก](https://github.com/ittchie/sch-accounting#ปล่อยเวอร์ชันใหม่)
