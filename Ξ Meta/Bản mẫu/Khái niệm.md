---
share: true
created: <% tp.date.now("YYYY-MM-DDTHH:mm" ) %>
updated: <% tp.date.now("YYYY-MM-DDTHH:mm" ) %>
---
<% tp.file.cursor() %>

```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[0]
```
