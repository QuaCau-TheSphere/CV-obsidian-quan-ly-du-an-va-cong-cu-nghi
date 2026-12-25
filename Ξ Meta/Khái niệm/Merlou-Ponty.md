---
share: true
created: 2026-12-08T14:46
updated: 2026-12-08T14:46
---
<% tp.file.cursor() %>

```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[0]
```
