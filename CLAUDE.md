@AGENTS.md

# โปรเจกต์: To-Do List (รายวัน)

## ภาพรวม
เว็บแอปสำหรับกำหนดสิ่งที่ต้องทำในแต่ละวัน (daily to-do list) สร้างด้วย Next.js (App Router, โฟลเดอร์ `app/`), React 19, TypeScript และ Tailwind CSS v4 (config แบบ CSS-based ผ่าน `@theme` ใน `app/globals.css` — ไม่มีไฟล์ `tailwind.config.js`)

## ฟีเจอร์หลัก / UI
- หน้าตา UI ให้อ้างอิงแนวทางแอพปฏิทิน (Calendar) บน iPhone
- ผู้ใช้เลือกวันที่ (date) และช่วงเวลา (time) แล้วเพิ่มรายการสิ่งที่ต้องทำผูกกับวัน/เวลานั้น
- แต่ละรายการ to-do ควรมีอย่างน้อย: ชื่องาน, วันที่, ช่วงเวลา (เริ่ม-จบ หรือเวลาเดียว), สถานะเสร็จ/ไม่เสร็จ

## Layout / Responsive
ต้องออกแบบ layout ให้ใช้งานได้ดีทั้งบนมือถือและคอมพิวเตอร์ (mobile-first ปรับด้วย Tailwind breakpoints)

## กติกาบังคับก่อน deploy
ทุกครั้งก่อนถือว่างานเสร็จหรือก่อน commit/deploy ให้รัน `npm run build` เพื่อเช็คว่า build ผ่านไม่มี error เสมอ เพื่อให้การ deploy ราบรื่น
