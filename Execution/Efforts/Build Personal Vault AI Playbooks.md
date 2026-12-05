---
type: effort-map
area:
  - "[[Personal Workflows]]"
  - "[[AI Exploration]]"
status: active
---

> [!warning]+ Atlas
>```dataview
>TABLE
>FROM "Atlas/Support Notes - Effort"
>WHERE type = "effort-support" AND effort = this.file.link
>```

---

> [!abstract]+ Projects
>```dataview
>TABLE nickname
>FROM "Execution/Projects"
>WHERE type = "project" AND effort = this.file.link
>```
