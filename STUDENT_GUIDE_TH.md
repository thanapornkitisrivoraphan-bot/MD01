# คู่มือนักศึกษา — สร้างเว็บจาก Markdown และ Template ทีละขั้น

## ก่อนเริ่ม

- ใช้บัญชี GitHub ของนักศึกษา (Public repo เฉพาะข้อมูลจำลอง)
- ติดตั้ง VS Code หากต้องการแก้ไฟล์ในเครื่อง
- เตรียมไฟล์เว็บจาก ZIP โดยแตกไฟล์ก่อน

## ขั้น A: เปิดและปรับไฟล์ (10 ขั้นตอน)

1. ดาวน์โหลดและแตก ZIP โปรเจกต์
2. เปิดโฟลเดอร์ใน VS Code ผ่าน `File → Open Folder`
3. เปิด `index.md` และอ่าน Front Matter ระหว่างเครื่องหมาย `---`
4. แก้ชื่อและคำบรรยายธุรกิจที่หน้าแรก โดยไม่ลบ Front Matter
5. เปลี่ยนข้อความตารางใน `catalog.md`
6. เปิด `showcase.md` สังเกตกล่องข้อความที่ลงท้ายด้วย `{: .tip }` เป็นต้น
7. เปลี่ยนรายละเอียดสินค้าใน `catalog/gift-box.md`
8. ดูภาพตัวอย่างใน `assets/images/` และเปลี่ยนภาพใหม่ถ้ามีสิทธิ์ใช้
9. ทดลอง Markdown Preview ด้วย `Ctrl + K` แล้ว `V` (ไม่ใช่หน้าตา Jekyll เต็มรูปแบบ)
10. บันทึกไฟล์ด้วย `Ctrl + S`

## ขั้น B: สร้าง Repo และ Publish (10 ขั้นตอน)

11. ไปที่ https://github.com/new และสร้าง Repository ชื่อ `markdown-showcase` แบบ Public
12. เปิด `_config.yml` ให้ตรงกับ `url` ของบัญชี เช่น `https://ชื่อบัญชี.github.io`
13. ตั้ง `baseurl: "/markdown-showcase"` (ตรงชื่อ Repository)
14. แก้ `aux_links` และ `gh_edit_repository` ให้เป็น Repo ของตนเอง
15. เข้า Repository → `Add file → Upload files`
16. ลาก **เนื้อหาภายในโฟลเดอร์โปรเจกต์** ไปยังพื้นที่ Upload (ลากจาก File Explorer ได้)
17. ตรวจว่า `index.md` และ `_config.yml` อยู่ root และ Commit changes
18. เข้า `Settings → Pages` → Source: `Deploy from a branch`, Branch `main`, Folder `/(root)` แล้ว Save
19. คลิก `Actions` ตรวจผลการ Deploy จนสำเร็จ
20. เปิด `https://ชื่อบัญชี.github.io/markdown-showcase/` และทดสอบ Search/เมนู/ลิงก์

## ขั้น C: ดูผลแบบ Live ใน VS Code (ตัวเลือก)

21. ติดตั้ง Ruby+Devkit ตามคู่มือ RubyInstaller for Windows (ไม่จำเป็นถ้าใช้ GitHub Pages อย่างเดียว)
22. เปิด VS Code Terminal ในโฟลเดอร์โปรเจกต์
23. `gem install bundler` หากคำสั่ง bundle ไม่พร้อมใช้งาน
24. `bundle install` — ติดตั้ง Jekyll และ Remote Theme Plugin
25. `bundle exec jekyll serve --livereload` — เริ่มเซิร์ฟเวอร์
26. เปิด `http://127.0.0.1:4000/markdown-showcase/` ใน Browser
27. แก้ `index.md` และกด Save เพื่อให้เซิร์ฟเวอร์โหลดผลลัพธ์ใหม่
28. กด `Ctrl + C` ใน Terminal เพื่อหยุดเซิร์ฟเวอร์
29. หากต้องการเผยแพร่ผล ให้ Commit/Push ขึ้น GitHub อีกครั้ง

## หากมีปัญหา

| อาการ | วิธีตรวจ |
|---|---|
| เว็บ 404 | ตรวจ Settings → Pages, Actions, ชื่อ `baseurl` และ Repository |
| เห็นข้อความไม่มีธีม | ตรวจ `remote_theme`, `plugins`, และ Actions |
| ภาพไม่แสดง | ตรวจ `assets/images` และ `baseurl` |
| เมนูย่อยไม่ปรากฏ | ตรวจ `has_children` และ `parent` ให้ตรงกัน |
| Search ไม่เจอคำไทย | ทดลองคำอังกฤษ `Markdown`, `Coffee`, `FAQ` และตรวจ build |
| Mermaid ไม่แสดง | ต้องเปิดหน้าเว็บ Jekyll ที่ Build แล้ว ไม่ใช่ Markdown Preview ปกติ และต้องเชื่อม CDN ได้ |
| Local Build ผิดพลาด | ตรวจ Ruby/Bundler และ `bundle install` ในโฟลเดอร์เดียวกับ `Gemfile` |

## หลักฐานงานส่ง

URL เว็บที่เปิดได้, URL Repository, ภาพหน้าแรก/เมนู/ค้นหา, ไฟล์ที่แก้จริง, รายการ Prompt AI และสรุปทดสอบ
