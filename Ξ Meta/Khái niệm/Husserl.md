---
share: true
updated: 2026-11-17T16:07
created: 2026-11-24T19:05
---
<% tp.file.cursor() %>

```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[0]
```
