---
layout: default
title: คำถามที่พบบ่อย
nav_order: 6
permalink: /faq/
---

# คำถามที่พบบ่อย (FAQ)

## เมนูคำถาม

- [เว็บไซต์นี้ขายสินค้าจริงไหม?](#real-shop)
- [แก้ชื่อร้านตรงไหน?](#edit-name)
- [เพิ่มหน้า Markdown ได้ไหม?](#add-page)
- [ค้นหาไม่เจอทำอย่างไร?](#search)
- [ทำไมภาพไม่ขึ้น?](#images)

## เว็บไซต์นี้ขายสินค้าจริงไหม? {#real-shop}

ไม่ใช่ เว็บไซต์นี้เป็นโครงงานจำลองสำหรับเรียน Markdown และ Jekyll

## แก้ชื่อร้านตรงไหน? {#edit-name}

แก้ใน `index.md` และแก้ `title` ใน `_config.yml` เพื่อให้ชื่อในเมนูเว็บไซต์เปลี่ยนตาม

## เพิ่มหน้า Markdown ได้ไหม? {#add-page}

ได้ สร้างไฟล์ `.md` ใหม่และใส่ YAML Front Matter ที่มี `layout: default`, `title` และ `nav_order` ถ้าเป็นเมนูย่อยให้ใส่ `parent:` ด้วย

## ค้นหาไม่เจอทำอย่างไร? {#search}

ตรวจว่า `search_enabled: true` และหน้าเว็บเผยแพร่เรียบร้อยแล้ว สำหรับภาษาไทยการแบ่งคำอาจไม่ครอบคลุมทุกกรณี ลองใช้คำอังกฤษ เช่น `coffee` หรือ `FAQ`

## ทำไมภาพไม่ขึ้น? {#images}

ตรวจชื่อไฟล์และโฟลเดอร์ให้ตรง โดยใช้ตัวช่วย Liquid เช่น

```markdown
![คำอธิบายรูป]({{ '/assets/images/hero.png' | relative_url }})
```

ตรวจว่า `baseurl` ใน `_config.yml` ตรงกับชื่อ Repository
