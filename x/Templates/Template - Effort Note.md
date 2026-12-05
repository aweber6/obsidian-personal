---
type: effort-map
area:
status:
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

<%*
// Auto-move to folder
await tp.file.move("Execution/Efforts/" + tp.file.title);
%>
