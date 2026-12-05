---
type: area-map
domain:
---

> [!warning]- Atlas
>```dataview
>TABLE
>FROM "Atlas/Support Notes - Area"
>WHERE type = "area-support" AND contains(area, this.file.link)
>```

---

> [!info]- Efforts
>```dataview
>TABLE nickname
>FROM "Execution/Efforts"
>WHERE type = "effort-map" AND contains(area, this.file.link)
>```

> [!abstract]- Projects
>```dataview
>TABLE nickname
>FROM "Execution/Projects"
>WHERE type = "project" AND contains(area, this.file.link)
>```

<%*
// Auto-move to Areas folder
await tp.file.move("Execution/Areas/" + tp.file.title);
%>
