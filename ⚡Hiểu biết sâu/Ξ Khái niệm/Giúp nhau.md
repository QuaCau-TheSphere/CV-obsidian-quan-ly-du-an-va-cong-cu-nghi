---
share: true
created: 2026-09-29T14:49
updated: 2026-09-29T14:49
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[3]
```
