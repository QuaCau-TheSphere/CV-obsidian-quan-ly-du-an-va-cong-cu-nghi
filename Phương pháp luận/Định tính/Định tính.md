---
share: true
created: 2026-07-16T13:25
updated: 2026-12-04T17:19
---
```dataview
LIST rows.file.link
FROM "Phương pháp luận/Định tính"
GROUP BY split(file.folder, "/")[2]
WHERE file.name != this.file.name
```