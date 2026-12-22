# จัดโต๊ะจีนตามฝ่าย (เวอร์ชัน 1.2.0)

หน้าเว็บจัดผังโต๊ะจีนสำหรับ GitHub Pages เก็บข้อมูลใน Google Sheets ผ่าน Apps Script

## ติดตั้งครั้งแรก

1. ติดตั้งฝั่ง Apps Script ให้เสร็จก่อน ตาม `วิธีติดตั้ง.txt` ในโฟลเดอร์ `apps-script` โดยตั้งรหัส `EDIT_PIN` และเลือก Who has access เป็น **Anyone** (ไม่ใช่ Anyone with Google account)
2. เปิด `index.html` ด้วย Notepad หา `const API_URL='';` แล้วใส่ลิงก์ที่ลงท้ายด้วย `/exec` ระหว่างเครื่องหมาย `' '`
3. สร้าง repository ใหม่ใน GitHub แล้วกด **Add file > Upload files** อัปโหลด `index.html` และ `README.md`
4. เปิด **Settings > Pages** เลือก **Deploy from a branch** เลือก `main` และ `/ (root)` แล้วกด Save
5. รอสักครู่ แล้วเปิดลิงก์ที่แสดงในหน้า Pages และใส่รหัส `EDIT_PIN`

ข้อมูลที่จัดไว้แล้วจะแสดงเองเมื่อใส่ `API_URL` เพราะดึงจาก Google Sheets ไม่ได้ฝังไว้ในไฟล์ชุดนี้ ถ้าไม่ใส่ `API_URL` จะเริ่มจากผังว่าง และข้อมูลจะอยู่เฉพาะในเบราว์เซอร์เครื่องนั้น

## อัปเดตเวอร์ชัน

1. อัปเดตฝั่ง Apps Script ก่อน
2. ใส่ `API_URL` เดิมลงใน `index.html` ของเวอร์ชันใหม่
3. อัปโหลดทับไฟล์เดิมใน repository

## ข้อห้าม

อย่าใส่รหัส `EDIT_PIN` หรือไฟล์ข้อมูล `.json` ลงใน repository
