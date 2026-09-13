---
share: true
created: 2023-05-26T14:51
updated: 2026-09-13T14:14
---

```dataview
LIST rows.file.link
FROM "⚡Hiểu biết sâu" 
WHERE file.name!=this.file.name
Group by split(file.folder,"/")[1]
```
Group by substring(file.folder,15)
