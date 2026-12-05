---
type: effort-map
area:
  - "[[TTC]]"
status: active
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

Take-it-week-by-week pregnancy approach: Given prior pregnancy losses, I’m intentionally staying focused on my current point in the pregnancy — not beyond the current week, and definitely not beyond the current trimester. I don’t want to plan ahead, discuss future milestones, or make arrangements tied to a future stage until I’m actually there. This isn’t about processing the past; it’s a forward-looking boundary to avoid having to mentally unwind plans if something changes.
