---
type: area-map
domain: travel & visits
---
## Trip List
>[!done]+ Upcoming
>```dataview
>TABLE status, trip-start, trip-end
>FROM "Execution/Projects"
>WHERE type = "project" AND trip-start AND !contains(list("complete", "discontinued"), status)
>SORT trip-start ASC
>```

>[!cite]- Complete
>```dataview
>TABLE default(trip-start, date-start) AS "trip-start", default(trip-end, date-end) AS "trip-end"
>FROM "Atlas/Reference Notes - Trip" OR "Execution/Projects"
>WHERE (type = "trip-reference" AND trip-status = "complete") OR (type = "project" AND trip-start AND status = "complete")
>SORT default(trip-start, date-start) DESC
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


