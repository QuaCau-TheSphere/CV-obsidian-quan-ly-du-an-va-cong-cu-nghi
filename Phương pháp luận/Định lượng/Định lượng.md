---
share: true
created: 2026-07-16T13:30
updated: 2026-12-04T17:19
---
Khái niệm:: [[Ξ Meta/Khái niệm/Định lượng|Định lượng]]
```dataview
LIST rows.file.link
FROM "Phương pháp luận/Định lượng"
GROUP BY split(file.folder, "/")[2]
WHERE file.name != this.file.name
```