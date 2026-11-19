---
share: true
created: 2026-11-12T17:07
updated: 2026-11-12T17:07
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[3]
```
