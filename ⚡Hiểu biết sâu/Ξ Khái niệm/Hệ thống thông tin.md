---
share: true
created: 2026-11-08T15:15
updated: 2026-11-08T15:15
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[3]
```
