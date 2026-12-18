# Inventory · Stock Controller

ระบบคลังสินค้าสำหรับโรงงาน (Warehouse & Stock Management) พัฒนาเพื่อใช้งานจริงภายในโรงงานผลิต
ครอบคลุมตั้งแต่รับเข้า เบิกจ่าย อนุมัติ แพ็กสินค้า ไปจนถึงรายงานสต็อกและประวัติการใช้งาน

> **หมายเหตุ:** repo นี้เป็น showcase สำหรับแสดงผลงานเท่านั้น ซอร์สโค้ดจริงเก็บเป็น private repository
> เพราะเป็นระบบที่ใช้งานในบริษัท ภาพหน้าจอทั้งหมดใช้ข้อมูลทดสอบ (mock data) ไม่มีข้อมูลจริงของบริษัท

![Dashboard](screenshots/dashboard.png)

## ฟีเจอร์หลัก

- **Dashboard** สรุปสต็อก ยอดเบิก/รับเข้า และกราฟแนวโน้ม
- **รับเข้า / เบิกจ่าย** พร้อมขั้นตอนขออนุมัติตามสิทธิ์ผู้ใช้
- **BOM (Bill of Materials)** ผูกวัตถุดิบกับสินค้า คำนวณการเบิกอัตโนมัติ
- **แพ็กสินค้า / Express / ยกเลิก-คืนสินค้า**
- **รายงาน** การเบิก การรับเข้า สต็อกคงเหลือทั้งหมด และประวัติการพิมพ์
- **Audit Log** บันทึกทุกการกระทำในระบบ แสดงผลเป็นภาษาไทยอ่านง่าย
- **ผู้ใช้และสิทธิ์** 4 ระดับ: admin, controller, user, clerk พร้อมระบบอนุมัติผู้สมัครใหม่
- **Stock health** แจ้งเตือนสินค้าใกล้หมด / เกินจุดสั่งซื้อ

## Tech Stack

| ส่วน | เทคโนโลยี |
| --- | --- |
| Frontend | React 19, Vite, CSS (custom theme, IBM Plex Sans Thai) |
| Backend | Node.js, Express 5 |
| Database | Prisma ORM, Microsoft SQL Server |
| Deploy | IIS / iisnode บน Windows hosting (Plesk), release แบบตรวจ hash ทุกไฟล์ก่อนเปิดใช้ |
| Testing | node --test (server), frontend unit tests |

## ภาพหน้าจอ

| เข้าสู่ระบบ | ขอเบิกสินค้า |
| --- | --- |
| ![Login](screenshots/login.png) | ![Request](screenshots/request.png) |

| รายงานสต็อกทั้งหมด | Audit Log |
| --- | --- |
| ![All stock](screenshots/report-all-stock.png) | ![Audit log](screenshots/audit-log.png) |

| จัดการผู้ใช้ |  |
| --- | --- |
| ![Users](screenshots/users.png) |  |

---

## English

**Inventory · Stock Controller** is a warehouse and stock management web app built for a real manufacturing plant:
goods receiving, material requests with approval flow, BOM-based withdrawals, packing, stock reports and a full audit log,
with role-based access (admin / controller / user / clerk).

Stack: React 19 + Vite, Express 5, Prisma, SQL Server, deployed on IIS.

This repository is a **showcase only**. The source code is kept private because the system is used in production.
All screenshots use mock data.

Developed by **Parichat** · [GitHub profile](https://github.com/Parichat65154)
