---
share: true
updated: 2026-12-11T19:58
created: 2026-12-02T10:47
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[1]
```
