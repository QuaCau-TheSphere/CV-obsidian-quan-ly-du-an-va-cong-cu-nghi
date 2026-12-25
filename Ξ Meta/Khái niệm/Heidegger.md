---
share: true
updated: 2026-12-12T16:00
created: 2026-11-27T14:27
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[0]
```
