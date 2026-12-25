---
share: true
created: 2026-12-11T20:17
updated: 2026-12-11T20:17
---
<% tp.file.cursor() %>

```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[0]
```
