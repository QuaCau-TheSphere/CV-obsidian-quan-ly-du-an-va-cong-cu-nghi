---
share: true
created: 2026-11-12T16:58
updated: 2026-11-12T16:59
---
[[Không biết]]
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[3]
```
