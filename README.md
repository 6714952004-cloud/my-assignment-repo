# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)


ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time


## สมาชิกผู้พัฒนา
นายพรัตน์ ฉัตรแก้ว(รหัสนักศึกษา 6714952004)
## วิธีการติดตั้งและรันระบบ
Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน config/servers.json
รันคำสั่ง:
   bash
   docker-compose up -d
   


## ผลการทดสอบการทำงาน


### ภาพแสดงสถานะระบบตอนปกติ (Online)
<img width="1920" height="1027" alt="Screenshot 2026-12-04 135117" src="https://github.com/user-attachments/assets/ca25979d-6ae3-4044-8693-54738255a176" />





### ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
<img width="1901" height="800" alt="Screenshot 2026-12-04 140908" src="https://github.com/user-attachments/assets/073435b2-d766-4240-9b33-50d2019312de" />
