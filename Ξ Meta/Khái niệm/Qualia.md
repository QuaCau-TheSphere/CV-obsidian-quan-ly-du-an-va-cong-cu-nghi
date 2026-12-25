---
share: true
created: 2026-12-08T12:03
updated: 2026-12-08T12:03
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[0]
```
