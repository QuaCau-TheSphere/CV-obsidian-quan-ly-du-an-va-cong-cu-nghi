---
share: true
created: 2024-09-07T21:40
updated: 2026-09-28T22:19
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[3]
```
