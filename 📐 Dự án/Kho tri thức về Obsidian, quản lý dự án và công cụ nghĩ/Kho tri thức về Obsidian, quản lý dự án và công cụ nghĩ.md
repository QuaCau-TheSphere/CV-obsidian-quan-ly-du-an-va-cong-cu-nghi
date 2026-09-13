---
share: true
created: 2023-10-28T22:41
updated: 2026-09-13T14:02
---

```dataview
LIST rows.file.link
FROM "📐 Dự án/Kho tri thức về Obsidian, quản lý dự án và công cụ nghĩ" 
WHERE file.name!=this.file.name
GROUP BY split(file.folder, "/")[2]
```
