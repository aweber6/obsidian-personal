---
type: area-map
domain: hobbies
---

> [!warning]+ Atlas
>```dataview
>TABLE
>FROM "Atlas/Support Notes - Area"
>WHERE type = "area-support" AND contains(area, this.file.link)
>```

>[!bug]- NOTE: Use ImagiKnit Gift Card ($50)

---

> [!info]- Efforts
>```dataview
>TABLE nickname
>FROM "Execution/Efforts"
>WHERE type = "effort-map" AND contains(area, this.file.link)
>```

> [!abstract]+ Projects
>```dataview
>TABLE nickname
>FROM "Execution/Projects"
>WHERE type = "project" AND contains(area, this.file.link)
>```
