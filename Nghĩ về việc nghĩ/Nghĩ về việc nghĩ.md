---
share: true
created: 2023-11-14T14:25
updated: 2026-11-19T20:43
---

```dataview
LIST rows.file.link
FROM "Nghĩ về việc nghĩ" 
WHERE file.name!=this.file.name
GROUP BY split(file.folder, "/")[1]
```
