---
layout: default
title: ทดลองลูกเล่น Template
nav_order: 5
permalink: /showcase/
---

# ทดลองลูกเล่นของ Just the Docs

ทุกส่วนด้านล่างใช้ Markdown, Front Matter และคุณสมบัติที่ธีมเตรียมให้

## สารบัญภายในหน้า
{: .no_toc }

1. TOC
{:toc}

## 1. ปุ่มสำเร็จรูป

[เปิดแคตตาล็อก]({{ '/catalog/' | relative_url }}){: .btn .btn-primary .mr-2 }
[ดู FAQ]({{ '/faq/' | relative_url }}){: .btn }

## 2. Labels / ป้ายสถานะ

สินค้าจำลอง
{: .label .label-green }

ข้อควรรู้
{: .label .label-blue }

ตัวอย่างเพิ่มเติม
{: .label .label-yellow }

## 3. Callouts / กล่องข้อความ

{: .tip }
> **เคล็ดลับ:** ใช้การจัดหน้าแบบเดียวกันได้ทุกหน้า เพียงกำหนดข้อความใน Markdown

{: .note }
> **ข้อควรรู้:** Search ด้านบนเป็นระบบที่ธีมให้มา ไม่ต้องเขียนโค้ดค้นหาเอง

{: .warning }
> **ข้อควรระวัง:** ข้อมูลสินค้าและราคาในโครงงานนี้เป็นข้อมูลจำลอง

{: .important }
> **สำคัญ:** เนื้อหาจริงที่เผยแพร่ต้องตรวจทานก่อนนำไปใช้ในเชิงธุรกิจ

## 4. ตาราง Markdown

| หัวข้อ | Markdown | เว็บไซต์สำเร็จรูป |
|---|:---:|:---:|
| แสดงหัวข้อ/ข้อความ | ✅ | ✅ |
| สร้างตารางข้อมูล | ✅ | ✅ |
| มี Search โดยไม่เขียน JS | ❌ | ✅ ด้วยธีม |
| มี Sidebar อัตโนมัติ | ❌ | ✅ ด้วยธีม |

## 5. Checklist

- [x] กำหนดชื่อเว็บไซต์
- [x] เลือก Template
- [ ] เปลี่ยนข้อมูลสินค้าเป็นของนักศึกษา
- [ ] ทดลองเผยแพร่ GitHub Pages

## 6. รูปภาพใน Markdown

![ตัวอย่างสินค้าสมุด]({{ '/assets/images/notebook.png' | relative_url }})

## 7. ตัวอย่าง Code Block พร้อมปุ่ม Copy

```markdown
# ชื่อสินค้า

## จุดเด่น
- จุดเด่นข้อที่ 1
- จุดเด่นข้อที่ 2

[ดูสินค้า](https://example.com)
```

ปุ่ม Copy ของธีมจะแสดงเมื่อเปิดเว็บไซต์ผ่าน HTTPS และเปิดฟีเจอร์ไว้ใน `_config.yml`

## 8. Mermaid Diagram / แผนภาพจากข้อความ

```mermaid
flowchart TD
    A[Markdown] --> B[Jekyll]
    B --> C[Template Just the Docs]
    C --> D[GitHub Pages]
```

## 9. เมนูหลายระดับและ Breadcrumbs

ลองคลิก [แคตตาล็อกสินค้า]({{ '/catalog/' | relative_url }}) แล้วเข้า [สินค้าชุดของขวัญ]({{ '/catalog/gift-box/' | relative_url }}) เพื่อดูเมนูย่อยและแถบเส้นทางหน้า

## 10. หน้า Layout อีกแบบ

[ลองเปิดหน้า Minimal ไม่มี Sidebar]({{ '/landing/' | relative_url }}){: .btn }

## 11. Dark Mode แบบตั้งค่า

ใน `_config.yml` เปลี่ยน `color_scheme: light` เป็น `color_scheme: dark` แล้ว Commit จากนั้นรอ GitHub Pages สร้างเว็บไซต์ใหม่ การเปลี่ยนแบบนี้เป็นการตั้งค่าทั้งเว็บไซต์ **ไม่ใช่ปุ่มสลับสีสดบนหน้าเว็บ**

## 12. ค้นหาทั้งเว็บไซต์

ใช้ช่อง Search ในส่วนหัวของธีม แล้วทดลองคำว่า **Markdown**, **Coffee**, **FAQ** หรือ **สินค้า**  
คำค้นภาษาไทยอาจมีข้อจำกัดในการแบ่งคำเมื่อเทียบกับภาษาอังกฤษ
