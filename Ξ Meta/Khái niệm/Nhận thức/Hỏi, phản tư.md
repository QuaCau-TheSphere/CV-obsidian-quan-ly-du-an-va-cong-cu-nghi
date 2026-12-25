---
share: true
created: 2024-07-28T21:54
updated: 2026-12-10T15:38
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[0]
WHERE file.name != this.file.name
```