---
share: true
created: 2026-11-10T11:33
updated: 2026-11-10T11:46
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[0]
```
