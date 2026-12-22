# จัดโต๊ะจีนตามฝ่าย (เวอร์ชัน 1.3.0)

หน้าเว็บจัดผังโต๊ะจีนสำหรับ GitHub Pages

| ไฟล์ | หน้าที่ |
|---|---|
| `index.html` | หน้าเว็บ (ใส่ลิงก์ Apps Script ที่ `API_URL` ไว้แล้ว) |
| `data.js` | ข้อมูลที่จัดไว้แล้ว ณ 22 ธ.ค. 2569 |

## ติดตั้งหรืออัปเดต

1. ใน repository กด **Add file > Upload files** ลาก `index.html`, `data.js` และ `README.md` ไปวาง **ทั้งสามไฟล์ที่ชั้นนอกสุด** แล้วกด Commit
2. ถ้ายังไม่เคยเปิด Pages: **Settings > Pages > Deploy from a branch** เลือก `main` และ `/ (root)`
3. รอ 1-2 นาที เปิดเว็บแล้วกด Ctrl+F5

## ข้อมูลที่แสดงมาจากไหน

- **ต่อ Apps Script ได้:** แสดงและบันทึกข้อมูลจาก Google Sheets ทุกคนเห็นชุดเดียวกัน
- **ต่อไม่ได้ หรือยังไม่ใส่รหัส:** แสดงข้อมูลจาก `data.js` แบบดูอย่างเดียว
- **ลบลิงก์ใน `API_URL` ออก:** เริ่มจาก `data.js` และแก้ไขได้ แต่เก็บเฉพาะในเบราว์เซอร์เครื่องนั้น

## ต่อ Apps Script ไม่ได้

- ต้องตั้ง `EDIT_PIN` ใน Script Properties
- **Deploy > Manage deployments** ต้องเป็น Execute as **Me** และ Who has access **Anyone** (ไม่ใช่ Anyone with Google account หรือเฉพาะองค์กร)
- ถ้าบัญชีองค์กรไม่มีตัวเลือก Anyone หน้า GitHub จะดูได้อย่างเดียว ให้แก้ข้อมูลผ่านลิงก์ Apps Script แทน

## ความเป็นส่วนตัว

ใครเปิดเว็บหรือ repository นี้ได้ จะเห็นชื่อฝ่าย จำนวนคน และเลขโต๊ะใน `data.js` โดยไม่ต้องใส่รหัส ถ้าไม่ต้องการ อย่าอัปโหลด `data.js` และห้ามใส่ `EDIT_PIN` ลงใน repository
