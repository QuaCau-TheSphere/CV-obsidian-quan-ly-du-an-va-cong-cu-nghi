---
share: true
created: 2023-06-09T12:01
updated: 2026-09-29T14:54
---
Khái niệm:: [[Ý tưởng]]
```dataview
LIST rows.file.link
FROM "⚡Hiểu biết sâu/Quản lý dự án, phát triển sản phẩm, xây dựng tổ chức/Phát triển sản phẩm/Nghiên cứu, tìm ý tưởng" 
GROUP BY split(file.folder, "/")[4]
WHERE file.name != this.file.name
```