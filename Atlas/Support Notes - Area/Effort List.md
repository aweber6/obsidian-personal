---
type: area-support
area:
  - "[[Personal Workflows]]"
---

### Efforts
> [!abstract]+ Active Efforts
>```dataview
>TABLE area
>FROM "Execution/Efforts"
>WHERE type = "effort-map" AND status = "active"
>```

> [!info]+ Someday Efforts
>```dataview
>TABLE area
>FROM "Execution/Efforts"
>WHERE type = "effort-map" AND status = "someday"
>```

> [!done]+ Completed Efforts
>```dataview
>TABLE area
>FROM "Execution/Efforts"
>WHERE type = "effort-map" AND status = "complete"
>```
