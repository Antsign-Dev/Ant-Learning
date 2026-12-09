# The Ant Times · แอพของมดงานการป้าย

หน้ารวมแอพของบริษัท มดงานการป้าย เปิดลิงก์เดียวแล้วเห็นทุกแอพ

## แอพในหน้านี้
| แอพ | ลิงก์ |
|---|---|
| ห้องเรียนวัสดุป้าย 3D (Sign Material Lab 3D) | https://antsign-dev.github.io/sign-learning/ |
| E-Learning ฝ่ายผลิต | https://antsign-dev.github.io/sign-machine-learning/ |
| ร้านเคลื่อนที่ 3D (Container Sign Showroom) | https://antsign-dev.github.io/sign-shop-3D/ |
| ปฏิทินวันหยุด 2570 | https://antsign-dev.github.io/Calendar_system/ |
| อนันตรา · ดูงานลูกค้า (อยู่ในเมนู ☰) | https://antsign-dev.github.io/mdngan-sign-system-anan/ |

## เอาขึ้น GitHub Pages
1. สร้าง repo ใหม่ใน `antsign-dev` เช่น `antsign-apps` (Public)
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (`index.html`, `favicon.png`, `apple-touch-icon.png`, `.nojekyll`, `README.md`)
3. ไปที่ **Settings → Pages** → Source: `Deploy from a branch` → Branch: `main` / `(root)` → Save
4. รอ 1–2 นาที แล้วเปิด `https://antsign-dev.github.io/antsign-apps/`

> ถ้าตั้งชื่อ repo เป็น `antsign-dev.github.io` ลิงก์จะสั้นเป็น `https://antsign-dev.github.io/`

## เพิ่มแอพใหม่
ใน `index.html` คัดลอกบล็อก `<a class="app c3" ...> ... </a>` หนึ่งอัน แล้วแก้ `href` ชื่อแอพ คำอธิบาย และรูป
ถ้าจะเพิ่มลิงก์ในเมนู ☰ อื่นๆ ให้คัดลอกบล็อก `<a class="mi" ...>` ในส่วน `<div class="panel">`
