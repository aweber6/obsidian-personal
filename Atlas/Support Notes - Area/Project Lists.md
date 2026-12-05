---
type: area-support
area:
  - "[[Personal Workflows]]"
---
### Projects
> [!abstract]+ Active Projects
>```dataview
>TABLE nickname, area, effort
>FROM "Execution/Projects"
>WHERE type = "project" AND status = "active"
>```

> [!question]+ Projects Waiting-For
>```dataview
>TABLE nickname
>FROM "Execution/Projects"
>WHERE type = "project" AND status = "waiting-for"
>```

> [!failure]+ Projects On-hold
>```dataview
>TABLE nickname
>FROM "Execution/Projects"
>WHERE type = "project" AND status = "on-hold"
>```

> [!info]+ Projects Someday
>```dataview
>TABLE nickname
>FROM "Execution/Projects"
>WHERE type = "project" AND status = "someday"
>```

> [!done]- Completed Projects
>```dataview
>TABLE nickname, end-date
>FROM "Execution/Projects"
>WHERE type = "project" AND status = "complete"
>```
