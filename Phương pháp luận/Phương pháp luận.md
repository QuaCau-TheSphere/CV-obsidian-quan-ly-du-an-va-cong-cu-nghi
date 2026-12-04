---
share: true
created: 2026-07-16T13:27
updated: 2026-12-04T17:18
---
[Methodology #1 - Cái gọi là Bản thể luận và nhận thức luận là gì?](https://ducanhwriter.substack.com/p/methodology-1-cai-goi-la-ban-the)

```dataview
LIST rows.file.link
FROM "⚡Hiểu biết sâu/Bản thể luận, nhận thức luận, phương pháp luận/Phương pháp luận"
GROUP BY split(file.folder, "/")[3]
WHERE file.name != this.file.name
```