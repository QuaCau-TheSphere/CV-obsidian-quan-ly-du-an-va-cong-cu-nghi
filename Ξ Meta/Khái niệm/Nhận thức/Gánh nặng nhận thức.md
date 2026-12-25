---
share: true
created: 2024-07-28T21:54
updated: 2026-12-11T19:51
aliases:
  - Nhức đầu
  - Quá tải nhận thức
  - Áp lực nhận thức
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[1]
WHERE file.name != this.file.name
```
