---
share: true
created: 2026-12-08T12:47
updated: 2026-12-08T12:47
---
<% tp.file.cursor() %>

```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[0]
```
