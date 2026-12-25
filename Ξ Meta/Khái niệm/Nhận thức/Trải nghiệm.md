---
share: true
created: 2023-09-05T16:17
updated: 2026-12-11T20:19
---
Khái niệm:: 
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[1]
```