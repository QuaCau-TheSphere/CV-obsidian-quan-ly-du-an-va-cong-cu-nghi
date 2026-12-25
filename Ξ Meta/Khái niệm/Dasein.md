---
share: true
created: 2026-12-08T19:59
updated: 2026-12-08T19:59
---
<% tp.file.cursor() %>

```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[0]
```
