---
share: true
created: 2023-05-26T14:51
updated: 2026-11-11T21:32
---
[[Hệ thống thông tin (kn)]]:
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[Hệ thống thông tin (kn)]])
GROUP BY split(file.folder, "/")[3]
```

[[⚡Hiểu biết sâu/Công nghệ thông tin/Hệ thống thông tin/Hệ thống thông tin|Hệ thống thông tin]]:
```dataview
LIST rows.file.link
FROM "⚡Hiểu biết sâu/Công nghệ thông tin/Hệ thống thông tin"
GROUP BY split(file.folder, "/")[3]
WHERE file.name != this.file.name
```