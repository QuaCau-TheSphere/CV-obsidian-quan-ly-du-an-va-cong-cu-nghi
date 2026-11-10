---
share: true
created: 2024-08-28T13:49
updated: 2026-10-23T12:33
aliases:
  - Công cụ nghĩ
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[3]
```