 
> [!note]- **[[2026-11-21 Daily Brief]]**

> [!cite]- **[[Effort List]]**
>```dataview
>TABLE area
>FROM "Execution/Efforts"
>WHERE type = "effort-map" AND status = "active"
>SORT area
>```

> [!Danger]+ Active Projects
>```dataview
>TABLE effort
>FROM "Execution/Projects"
>WHERE type = "project" AND status = "active"
>SORT effort DESC
>```

> [!question]+ Projects Waiting-For
>```dataview
>TABLE nickname
>FROM "Execution/Projects"
>WHERE type = "project" AND status = "waiting-for"
>```

> [!quote]- **[[Project Lists]]**

> [!warning]+ Unprocessed Daily Notes
>```dataview
>TABLE
>FROM "Calendar"
>WHERE type = "daily-note" AND processed = false
>SORT date ASC
>```

---
## Calendar

>[!success]- **[Year at a glance](https://docs.google.com/spreadsheets/u/1/d/1lQF-xTdK9_ovgGyZnhdDc_owK-_O8-FKitJq7QWVXWU/edit?gid=1104516055#gid=1104516055)**

> [!note]+ Trips
>```dataview
>TABLE date-start
>FROM "Atlas/Reference Notes - Trip"
>WHERE type = "trip-reference" AND trip-status = "upcoming"
>SORT date-start ASC
>```

> [!example]+ Visits
>```dataview
>TABLE date-start
>FROM "Atlas/Reference Notes - Visit"
>WHERE type = "visit-reference" AND visit-status = "upcoming"
>SORT date-start ASC
>```

> [!Cite]+ Appointments
>```dataview
>TABLE date
>FROM "Atlas/Reference Notes - Doctor Appointments"
>WHERE type = "doctor-appointment" AND status = "upcoming"
>SORT date ASC
>```

---
## Atlas

> [!Missing]- Career
>```dataview
>TABLE
>FROM "Execution/Areas"
>WHERE type = "area-map" AND domain = "career"
>```

> [!help]- Finance
>```dataview
>TABLE
>FROM "Execution/Areas"
>WHERE type = "area-map" AND domain = "finance"
>```

> [!check]- Health
>```dataview
>TABLE
>FROM "Execution/Areas"
>WHERE type = "area-map" AND domain = "health"
>```

> [!hint]- Hobbies
>```dataview
>TABLE
>FROM "Execution/Areas"
>WHERE type = "area-map" AND domain = "hobbies"
>```

> [!info]- Home
>```dataview
>TABLE
>FROM "Execution/Areas"
>WHERE type = "area-map" AND domain = "home"
>```

> [!example]- Personal Systems
>```dataview
>TABLE
>FROM "Execution/Areas"
>WHERE type = "area-map" AND domain = "personal systems"
>```

> [!cite]- Relationships
>```dataview
>TABLE
>FROM "Execution/Areas"
>WHERE type = "area-map" AND domain = "relationships"
>```

> [!error]- Travel & Visits
>```dataview
>TABLE
>FROM "Execution/Areas"
>WHERE type = "area-map" AND domain = "travel & visits"
>```
