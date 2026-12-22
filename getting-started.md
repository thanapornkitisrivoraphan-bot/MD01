---
layout: default
title: คู่มือแก้เว็บด้วย Markdown
nav_order: 9
permalink: /getting-started/
---

# เริ่มต้นแก้เว็บไซต์ด้วย Markdown

เริ่มจากแก้เนื้อหาก่อน ไม่ต้องแก้โค้ดธีม

## 1. แก้หน้าแรก

เปิด `index.md` ใน VS Code หรือ GitHub Editor แล้วเปลี่ยนชื่อธุรกิจ คำอธิบาย และข้อความแนะนำ

## 2. ฝึก Markdown เบื้องต้น

| ต้องการทำ | เขียน Markdown |
|---|---|
| หัวข้อใหญ่ | `# หัวข้อ` |
| หัวข้อรอง | `## หัวข้อรอง` |
| ตัวหนา | `**ข้อความ**` |
| รายการ | `- รายการ` |
| ลิงก์ | `[ข้อความ](https://example.com)` |
| รูปภาพ | `![ชื่อภาพ](path/image.png)` |

## 3. ทดลองเพิ่มข้อมูลในตาราง

```markdown
| สินค้า | ราคา |
|---|---:|
| สินค้า A | 200 |
| สินค้า B | 350 |
```

## 4. ทดลองใช้ปุ่มจากธีม

```markdown
[ดูรายละเอียด](https://example.com){: .btn .btn-primary }
```

## 5. ดูผลบน VS Code และ GitHub Pages

**ดู Markdown แบบเร็ว:** เปิด `.md` แล้วกด `Ctrl + K`, `V` ใน VS Code  
**ดูผลพร้อม Theme:** ต้องรัน Jekyll และเปิด `localhost:4000`  
**เปิดเว็บจริง:** Commit แล้วตรวจ Settings → Pages ใน GitHub

[ดูหน้าทดลองลูกเล่น]({{ '/showcase/' | relative_url }}){: .btn .btn-primary }
