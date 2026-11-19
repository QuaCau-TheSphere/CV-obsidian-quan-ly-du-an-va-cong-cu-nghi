---
share: true
created: 2026-09-26T14:31
updated: 2026-09-26T14:31
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[3]
```
