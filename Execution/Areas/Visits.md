---
type: area-map
domain: travel & visits
---

>[!done]+ Visit List
>![[visits.base#All]]

---

> [!warning]+ Atlas
>```dataview
>TABLE
>FROM "Atlas/Support Notes - Area"
>WHERE type = "area-support" AND contains(area, this.file.link)
>```

---

> [!info]+ Efforts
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

