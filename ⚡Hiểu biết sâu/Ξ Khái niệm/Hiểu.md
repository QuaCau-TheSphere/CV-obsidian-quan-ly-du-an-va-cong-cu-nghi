---
share: true
created: 2026-02-03T13:34
updated: 2026-09-05T20:20
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[3]
```
