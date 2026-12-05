---
type: area-map
domain: health
---
## Appointment List
>[!done]+ Upcoming
>```dataview
>TABLE date
>FROM "Atlas/Reference Notes - Doctor Appointments"
>WHERE type = "doctor-appointment" AND status = "upcoming"
>SORT date ASC
>```

>[!cite]- Complete
>```dataview
>TABLE date
>FROM "Atlas/Reference Notes - Doctor Appointments"
>WHERE type = "doctor-appointment" AND status = "complete"
>SORT date DESC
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


