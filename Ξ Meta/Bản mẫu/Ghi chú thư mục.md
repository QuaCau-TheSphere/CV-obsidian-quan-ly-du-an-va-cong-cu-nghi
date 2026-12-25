---
share: true
created: <% tp.date.now("YYYY-MM-DDTHH:mm" ) %>
updated: <% tp.date.now("YYYY-MM-DDTHH:mm" ) %>
---
<% tp.file.cursor() %>
```dataview
LIST
FROM "Ξ Meta_1/Bản mẫu/Dự án"
WHERE file.name != this.file.name
```
