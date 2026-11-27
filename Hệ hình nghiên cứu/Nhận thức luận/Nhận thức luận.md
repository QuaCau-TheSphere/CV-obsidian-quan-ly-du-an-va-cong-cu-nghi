---
share: true
created: 2026-07-16T13:25
updated: 2026-11-20T15:43
---
```dataview
LIST rows.file.link
FROM "Hệ hình nghiên cứu/Nhận thức luận"
GROUP BY split(file.folder, "/")[3]
WHERE file.name != this.file.name
```