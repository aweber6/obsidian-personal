---
type: area-map
domain: travel & visits
---
## Visit List
>[!done]+ Upcoming
>```dataview
>TABLE visit-status, date-start, date-end
>FROM "Atlas/Reference Notes - Visit"
>WHERE type = "visit-reference" AND visit-status = "upcoming"
>SORT date-start ASC
>```

>[!cite]- Complete
>```dataview
>TABLE visit-status, date-start, date-end
>FROM "Atlas/Reference Notes - Visit"
>WHERE type = "visit-reference" AND visit-status = "complete"
>SORT date-start ASC
>```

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

