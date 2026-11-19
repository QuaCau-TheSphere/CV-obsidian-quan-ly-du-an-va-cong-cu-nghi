---
share: true
created: 2026-08-12T01:45
updated: 2026-08-12T01:45
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[3]
```
