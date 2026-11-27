---
share: true
created: 2023-11-07T14:28
updated: 2026-11-19T20:43
---

```dataview
LIST rows.file.link
FROM "Quản lý dự án, phát triển sản phẩm, xây dựng tổ chức" 
WHERE file.name!=this.file.name
GROUP BY split(file.folder, "/")[1]
```
