---
share: true
created: 2026-11-10T21:22
updated: 2026-11-10T21:24
---
```dataview
LIST rows.file.link
FROM "⚡Hiểu biết sâu/Công nghệ thông tin/Hệ thống thông tin"
GROUP BY split(file.folder, "/")[3]
WHERE file.name != this.file.name
```