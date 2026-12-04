# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์ ประกอบด้วย Backend (Flask API) ที่ทดสอบการเชื่อมต่อแบบ TCP และ Frontend (Flask) ที่แสดงผลเป็นตาราง โดยสถานะจะอัปเดตทุกครั้งที่โหลดหน้าเว็บใหม่

## สมาชิกผู้พัฒนา
- นายธัชพล ขจรชีพ 6714951006

## โครงสร้างโฟลเดอร์
```
├── docker-compose.yml
├── config/servers.json      # รายการเซิร์ฟเวอร์ที่ต้องการตรวจสอบ
├── docs/screenshots/        # ภาพผลการทำงาน
└── src/
    ├── backend/             # API ตรวจสอบสถานะ (พอร์ต 9500)
    ├── frontend/            # หน้าเว็บแสดงผล
    └── load-balance/        # แบบฝึกหัด Load Balancer (HAProxy)
```

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker compose up -d --build
   ```
4. เปิดเบราว์เซอร์ที่ http://localhost:8080
5. หยุดระบบ:
   ```bash
   docker compose down
   ```

## Load Balancer (HAProxy)
กระจายคำขอแบบ Round Robin ไปยังเซิร์ฟเวอร์ 2 เครื่อง ใช้พอร์ต 8080 เช่นเดียวกัน จึงต้องหยุดระบบตรวจสอบสถานะก่อน
```bash
cd src/load-balance
docker compose up -d --build
curl http://localhost:8080
docker compose down
```

![Load Balancer Server 1](docs/screenshots/loadbalancer-server1.png)
![Load Balancer Server 2](docs/screenshots/loadbalancer-server2.png)

## ผลการทดสอบการทำงาน

### ภาพแสดงสถานะระบบตอนปกติ (Online)
![Server Online](docs/screenshots/dashboard-online.png)

### ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
![Server Offline](docs/screenshots/dashboard-offline.png)
