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
<img width="294" height="159" alt="Screenshot 2026-12-04 143904" src="https://github.com/user-attachments/assets/2cf88dc3-6ba5-4ee4-9d57-f533632f24d4" />
<img width="275" height="94" alt="Screenshot 2026-12-04 143908" src="https://github.com/user-attachments/assets/a6d97dac-0c09-40d0-b56b-788f9bd4d17c" />


### ภาพแสดงสถานะระบบตอนปกติ (Online)
<img width="1920" height="1027" alt="Screenshot 2026-12-04 135117" src="https://github.com/user-attachments/assets/ca25979d-6ae3-4044-8693-54738255a176" />





### ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
<img width="1901" height="800" alt="Screenshot 2026-12-04 140908" src="https://github.com/user-attachments/assets/073435b2-d766-4240-9b33-50d2019312de" />
