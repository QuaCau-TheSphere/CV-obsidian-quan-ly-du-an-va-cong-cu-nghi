---
share: true
created: 2026-12-15T14:25
updated: 2026-12-15T14:25
---
<% tp.file.cursor() %>

```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[0]
```
