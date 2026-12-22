# ถ้าจะนำ Template ใหม่นี้ไปใช้กับ IT2027/ai-markdown-shop เดิม

**ข้อควรระวัง:** เว็บไซต์เดิมใช้ไฟล์ `_layouts/default.html` และ `assets/css/style.css` ที่สร้างเอง ซึ่งอาจทับ Layout และสีของ Just the Docs

## วิธีที่แนะนำ — สร้าง Repository ใหม่

สร้าง `IT2027/markdown-showcase` แล้ว Upload ไฟล์ใหม่ทั้งหมด (ไม่มีผลต่อ `ai-markdown-shop` เดิม)

## หากจำเป็นต้องแทนใน Repo เดิม

1. ดาวน์โหลด ZIP สำรอง Repository เดิมก่อน
2. สร้าง Branch สำรองหรือใช้ Repository ใหม่สำหรับทดลอง
3. ตรวจไฟล์ `_layouts/default.html` และ CSS เดิม แล้วลบหรือย้ายออกจากโฟลเดอร์ที่ Jekyll อ่าน (หลังสำรองแล้วเท่านั้น)
4. คัดลอก Markdown และ `_config.yml` จาก Template ใหม่นี้
5. เปลี่ยน `_config.yml`:
   - `baseurl: "/ai-markdown-shop"`
   - `aux_links` และ `gh_edit_repository` ให้ชี้ Repo เดิม
6. ตรวจว่าไม่มี Front Matter ที่เรียก Layout เดิมที่ไม่อยู่แล้ว
7. GitHub → Actions → ตรวจ Build ผ่าน
8. เปิด https://it2027.github.io/ai-markdown-shop/

**ห้ามคัดลอก `_layouts` ของเว็บเดิมกลับเข้าโปรเจกต์นี้** เพราะธีมใหม่มี Layout ของตัวเอง
