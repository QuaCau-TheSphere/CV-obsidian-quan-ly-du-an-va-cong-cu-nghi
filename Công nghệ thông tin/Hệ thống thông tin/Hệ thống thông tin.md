---
share: true
created: 2026-11-10T21:22
updated: 2026-11-19T20:44
---
```dataview
LIST rows.file.link
FROM "Công nghệ thông tin/Hệ thống thông tin"
WHERE file.name != this.file.name
GROUP BY split(file.folder, "/")[2]
```