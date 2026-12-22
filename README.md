# Markdown Template Showcase — Andaman Creative Hub

โปรเจกต์เว็บ Markdown **ใช้ธีมสำเร็จรูป Just the Docs** และ GitHub Pages โดยไม่ต้องเขียน HTML, CSS หรือ JavaScript แบบกำหนดเอง

## ฟีเจอร์ที่ทดลองได้

1. Responsive Sidebar และเมนูหลายระดับ
2. Search จากธีม
3. Breadcrumbs
4. ตาราง Markdown + Gallery จาก Markdown Table
5. Buttons และ Labels
6. Callouts หลายสี
7. Mermaid Flowchart จาก Markdown
8. Table of Contents ภายในหน้า
9. Code Block พร้อม Copy
10. Back to Top
11. Dark/Light สีทั้งเว็บผ่าน YAML
12. Layout แบบ Minimal / Default
13. Download CSV
14. Edit this page บน GitHub

## ขั้นตอนเริ่มต้น (GitHub Pages)

**แนะนำให้สร้าง Repository ใหม่:** `IT2027/markdown-showcase` เพื่อไม่ทับเว็บ `ai-markdown-shop` เดิม

1. สร้าง Public Repository ชื่อ `markdown-showcase`
2. อัปโหลด **ไฟล์และโฟลเดอร์ด้านใน ZIP** ไปไว้ระดับ root (อย่าอัปโหลด ZIP ตรง ๆ)
3. ตรวจ `_config.yml`:
   - `url: "https://it2027.github.io"`
   - `baseurl: "/markdown-showcase"`
4. ไปที่ `Settings → Pages → Source: Deploy from a branch → main → /(root)` กด Save
5. ตรวจ `Actions` รอ Build/Deploy สำเร็จ
6. เปิด `https://it2027.github.io/markdown-showcase/`

หากใช้ชื่อบัญชีหรือชื่อ repo อื่น **ต้องแก้ `url`, `baseurl`, `aux_links` และ `gh_edit_repository`** ให้ตรง

## ดูเว็บใน VS Code แบบเปลี่ยนแล้วเห็นผล

ต้องมี Ruby+Devkit, Bundler และ Jekyll สำหรับการเรนเดอร์ธีมเต็มรูปแบบ

```sh
bundle install
bundle exec jekyll serve --livereload
```

เปิด `http://127.0.0.1:4000/markdown-showcase/`

> `Markdown Preview` ใน VS Code แสดงได้เพียงเนื้อหาพื้นฐาน ไม่ใช่หน้าตาและ Search ของ Jekyll Template

## เอกสารสำหรับครูและนักศึกษา

- `STUDENT_GUIDE_TH.md` — สร้าง GitHub Pages ทีละขั้น
- `TEACHER_GUIDE_TH.md` — แผนสอนและแนวการสาธิต
- `LAB_A_TH.md` — Lab พื้นฐาน
- `LAB_B_TH.md` — Lab ท้าทาย
- `MIGRATE_EXISTING_TH.md` — กรณีต้องการนำธีมนี้ไปแทน Repo เดิม
- `QUALITY_CHECK_TH.md` — Checklists ตรวจงาน

## ข้อจำกัด

- Theme เป็นของโครงการ Just the Docs (MIT License) และโหลดจาก GitHub ระหว่าง Build
- Search ใช้ lunr.js จากธีม และการค้นภาษาไทยอาจมีข้อจำกัดการตัดคำ
- เว็บนี้เป็น Static Site **ไม่มีระบบตะกร้า สั่งซื้อ ชำระเงิน สมัครสมาชิก หรือฐานข้อมูล**
- ราคาทั้งหมดเป็นข้อมูลจำลอง
- ยังไม่ได้เผยแพร่บนบัญชี GitHub ของอาจารย์ โปรดตรวจสถานะหลัง Upload

## แหล่งอ้างอิง

- https://just-the-docs.com/
- https://github.com/just-the-docs/just-the-docs
- https://docs.github.com/en/pages
