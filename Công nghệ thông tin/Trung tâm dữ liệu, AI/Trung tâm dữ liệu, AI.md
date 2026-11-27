---
share: true
created: 2024-07-20T13:22
updated: 2026-11-19T20:45
---
Khái niệm:: [[Dữ liệu]], [[AI]]

```dataview
LIST rows.file.link
FROM "Công nghệ thông tin/Trung tâm dữ liệu, AI" 
WHERE file.name !=this.file.name
group by split(file.folder, "/" )[2]
```

## Nơi thảo luận
![](https://i.imgur.com/tl5D9i8.png)
