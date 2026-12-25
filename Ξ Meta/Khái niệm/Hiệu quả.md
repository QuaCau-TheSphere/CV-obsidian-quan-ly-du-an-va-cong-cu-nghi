---
share: true
updated: 2026-12-08T14:49
created: 2026-11-26T13:55
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[0]
```
