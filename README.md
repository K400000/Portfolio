# 📁 Practicum Portfolio Project

เว็บไซต์ Portfolio ส่วนตัวสำหรับแสดงข้อมูลนักศึกษา สร้างขึ้นเป็นส่วนหนึ่งของวิชา Practicum ปีการศึกษาที่ 2

---

## 🧑‍💻 เกี่ยวกับโปรเจค

เว็บ Portfolio นี้แสดงข้อมูลเกี่ยวกับ **Supasin Khamphayae** นักศึกษาภาควิชา Computer Science มหาวิทยาลัยเกษตรศาสตร์ วิทยาเขตศรีราชา โดยจะแสดงข้อมูลหลัก 2 ส่วน ได้แก่

- **ข้อมูลโปรไฟล์** — ชื่อ รูปภาพ กิจกรรม และลิงก์โซเชียลมีเดีย
- **ผลการเรียน** — รายวิชาและเกรดจำแนกตามปีและภาคการศึกษา

---

## 🛠️ ภาษาและเทคโนโลยีที่ใช้

| เทคโนโลยี | บทบาท |
|---|---|
| **Vue 3** | JavaScript Framework สำหรับสร้าง UI |
| **Vite** | Build tool และ Dev Server |
| **SCSS (Sass)** | จัดการ CSS ให้เป็นระเบียบ |
| **JSON Server** | จำลอง REST API จากไฟล์ JSON |
| **Bootstrap Icons** | ไอคอนต่าง ๆ ในเว็บ |
| **Concurrently** | รัน Dev Server และ API Server พร้อมกัน |

---

## 📂 โครงสร้างโปรเจค

```
Practicum-Portfolio-Project/
├── data/
│   └── db.json          # ฐานข้อมูล JSON (ข้อมูลโปรไฟล์ + รายวิชา)
├── src/
│   ├── components/
│   │   ├── Profile.vue      # แสดงข้อมูลโปรไฟล์นักศึกษา
│   │   ├── GradeRecord.vue  # แสดงตารางผลการเรียน
│   │   ├── Navbars.vue      # แถบนำทาง
│   │   └── Footers.vue      # ส่วนท้ายของหน้า
│   ├── App.vue          # Component หลัก
│   └── main.js          # Entry point
├── package.json         # Dependencies และ Scripts
└── vite.config.js       # การตั้งค่า Vite
```

---

## 🗄️ การเก็บข้อมูล

ข้อมูลทั้งหมดเก็บอยู่ในไฟล์ **`data/db.json`** แบ่งออกเป็น 2 ส่วนหลัก:

### 1. `profile` — ข้อมูลส่วนตัว
```json
{
  "profile": {
    "firstName": "Supasin",
    "lastName": "Khamphayae",
    "studentId": "6730200359",
    "major": "Computer Science",
    "university": "Kasetsart University Sriracha Campus",
    "activities": [...],
    "socialLinks": [...]
  }
}
```

### 2. `courses` — รายวิชาและเกรด
```json
{
  "courses": [
    {
      "id": "c101",
      "year": 1,
      "semester": 1,
      "code": "01418112",
      "name": "Fundamental Programming Concepts",
      "credits": 3,
      "grade": "A"
    }
  ]
}
```

> ข้อมูลถูกดึงมาผ่าน **JSON Server** ซึ่งทำหน้าที่เป็น REST API ที่ port `3001`

---

## 🚀 วิธีรันโปรเจค

### ติดตั้ง Dependencies
```bash
npm install
```

### รันทั้ง Frontend และ API Server พร้อมกัน
```bash
npm run dev:all
```

หรือรันแยกกัน:
```bash
npm run server   # เริ่ม JSON Server ที่ http://localhost:3001
npm run dev      # เริ่ม Vite Dev Server ที่ http://localhost:5173
```

---

## 👤 เจ้าของโปรเจค

**Supasin Khamphayae** | Student ID: 6730200359  
Computer Science, Year 2 — Kasetsart University Sriracha Campus  
GitHub: [@K400000](https://github.com/K400000)
