---
share: true
created: 2025-05-26T19:55
updated: 2026-11-02T21:53
aliases:
  - mental model
---
```dataview
LIST rows.file.link
WHERE contains(khái-niệm, [[]])
GROUP BY split(file.folder, "/")[0]
```