---
share: true
created: 2026-09-28T15:41
updated: 2026-09-28T15:41
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[3]
```
