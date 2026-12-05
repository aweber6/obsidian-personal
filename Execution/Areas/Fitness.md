---
type: area-map
domain: health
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

## Links
- [Workout Split](https://docs.google.com/spreadsheets/d/1Cix6gA91p6wQdqKudC28s_Mm82I0cffbGPx7ku2rUik/edit?gid=1672100347#gid=1672100347)
- [XLS] | [Spring 2026 Pool Schedule](https://docs.google.com/spreadsheets/d/1jP5JF_YCLKtlJ3CaETg0-ryikzmLYdOEg3vM-r-tCbA/edit?gid=1848935560#gid=1848935560)
- [XLS] | [Summer 2026 Pool Schedule](https://docs.google.com/spreadsheets/d/1ByteWTZo0iGM6tJZCFGt0A0w91_VKtf6ZIDPiJmxl14/edit?usp=sharing)


