---
share: true
updated: 2026-11-28T16:43
created: 2026-11-27T14:19
---

```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[2]
```
