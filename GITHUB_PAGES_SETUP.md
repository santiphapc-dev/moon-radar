# คู่มือเอาเว็บ `Santiphap DEV` ขึ้น GitHub Pages (3 นาทีจบ!)

## ขั้นตอนที่ 1: แก้ 3 ค่าในไฟล์ก่อนอัปโหลด
1. เปิด `index.html` และ `privacy-policy.html` แล้วแทนที่:
   - `your-email@example.com` → **อีเมลติดต่อจริงของคุณ** (สำคัญสำหรับ Google Play Console!)
   - `https://ko-fi.com/YOUR_USERNAME` → **ลิงก์ Ko-fi หรือ Buy Me a Coffee จริงของคุณ**
   - `#play-store-link` → **ลิงก์หน้าแอปบน Google Play Store** (หลังจากแอปได้รับอนุมัติแล้ว)

## ขั้นตอนที่ 2: สร้าง Repository บน GitHub & เปิด GitHub Pages
1. ล็อกอิน GitHub → กด **New repository**
2. ตั้งชื่อ Repo เป็น **`moon-radar`** (หรือ **`<username>.github.io`** ถ้าอยากได้โดเมนสั้นสุด) → เลือก **Public** → กด **Create repository**
3. กด **Add file → Upload files** แล้วลากไฟล์ทั้งหมดในโฟลเดอร์ `santiphap-dev-site/` (`index.html`, `privacy-policy.html`, `styles.css`, โฟลเดอร์ `assets/`) ขึ้นไป → กด **Commit changes**
4. ไปที่ **Settings → Pages** → ช่อง *Branch* เลือก **`main`** / **`/(root)`** → กด **Save**

## ขั้นตอนที่ 3: นำ URL ไปกรอกใน Google Play Console
รอ ~1–2 นาที จะได้ลิงก์ HTTPS ฟรีถาวร:
- **หน้าเว็บหลัก (`Santiphap DEV` + ปุ่มเลี้ยงกาแฟ):** `https://<username>.github.io/moon-radar/`
- **Privacy Policy URL (นำไปวางใน *App content → Privacy policy*):** `https://<username>.github.io/moon-radar/privacy-policy.html`

> **หมายเหตุความปลอดภัย:** แอป `Moon Radar` เองยังคง **ออฟไลน์ 100%** ไม่มีปุ่ม Donate และไม่มีสิทธิ์ `INTERNET` ส่วนปุ่มเลี้ยงกาแฟอยู่บนหน้าเว็บภายนอกนี้เท่านั้น ปลอดภัยต่อบัญชี Google Play Console 100% ครับ
