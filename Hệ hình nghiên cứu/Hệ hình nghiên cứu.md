---
share: true
created: 2024-09-30T15:13
updated: 2026-11-19T20:44
---
[Methodology #1 - Cái gọi là Bản thể luận và nhận thức luận là gì?](https://ducanhwriter.substack.com/p/methodology-1-cai-goi-la-ban-the)
```dataview
LIST rows.file.link
FROM "Hệ hình nghiên cứu"
GROUP BY split(file.folder, "/")[1]
WHERE file.name != this.file.name
```