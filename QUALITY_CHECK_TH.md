# Checklist ทดสอบเว็บไซต์ Markdown + Template

## ก่อนเผยแพร่

- [ ] `index.md` และ `_config.yml` อยู่ root ของ Repository
- [ ] `remote_theme` และ `plugins` ถูกต้อง
- [ ] `url` / `baseurl` ตรงกับ Repository จริง
- [ ] ไม่มี `_layouts/default.html` เก่ามาทับ Theme
- [ ] ใช้ข้อมูลจำลองและภาพที่มีสิทธิ์เผยแพร่
- [ ] ตรวจราคาตามบทบาทข้อมูลตัวอย่าง ไม่อ้างว่าเป็นราคาจริง

## หลังเผยแพร่

- [ ] เปิด Home ได้ ไม่มี 404
- [ ] เมนูแสดงหลายระดับตาม Parent/Child
- [ ] Breadcrumbs แสดงบนหน้าสินค้าย่อย
- [ ] Search ทำงานด้วยคำว่า `Markdown` หรือ `Coffee`
- [ ] กล่องสี Buttons และ Labels แสดงตามธีม
- [ ] Mermaid แสดงถ้าเครือข่ายเข้าถึง CDN ได้
- [ ] Code Copy ใช้งานบน HTTPS ได้
- [ ] รูปภาพ/ลิงก์/ดาวน์โหลด CSV ทำงาน
- [ ] มือถือเปิดเมนูและอ่านตารางได้
- [ ] Dark Theme ทำงานหลังแก้ `_config.yml` และ Rebuild

## บันทึกการตรวจ

| จุดตรวจ | ผ่าน/ไม่ผ่าน | สาเหตุ | วิธีแก้ |
|---|---|---|---|
| Home | | | |
| Navbar/Sidebar | | | |
| Image | | | |
| Search | | | |
| Dark | | | |
