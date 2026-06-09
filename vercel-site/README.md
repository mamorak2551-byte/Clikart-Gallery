การนำขึ้น Vercel (Static site)

วิธีที่ 1 — ผ่าน Vercel Dashboard (แนะนำ)
- เปิด https://vercel.com
- กด "New Project" → เลือก repository (เช่น GitHub) แล้วเชื่อมต่อ
- เลือก repository ที่เก็บโฟลเดอร์ `vercel-site` หรือ push โฟลเดอร์นี้ไปยัง repository และ import
- Vercel จะ deploy โดยอัตโนมัติ

วิธีที่ 2 — ใช้ Vercel CLI (เครื่องคุณต้องติดตั้ง Node.js)

ติดตั้ง Vercel CLI (ถ้าจำเป็น):

```bash
npm i -g vercel
```

เข้าไปที่โฟลเดอร์ `vercel-site` แล้วรัน:

```bash
cd vercel-site
vercel    # ติดตั้งครั้งแรกจะขอ login/เชื่อมบัญชี
vercel --prod   # deploy เป็น production
```

หมายเหตุ
- โฟลเดอร์นี้เป็น static site (ไฟล์ `index.html`) — ไม่มี backend จึงเหมาะกับ Vercel static deployment.
- ถ้าต้องการให้ชื่อโดเมนตรงกับโปรเจค ให้ตั้งค่าโดเมนผ่าน Dashboard ของ Vercel.
