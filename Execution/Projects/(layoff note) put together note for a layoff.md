---
home: "[[Home]]"
type: project
project-id: P0005
nickname: layoff note
slug: layoff_note_P0005
status: someday
start-date: 2026-04-03
end-date:
area:
  - "[[Career]]"
effort:
---

>[!Done]+ Tasks
>![[project tasks.base]]

---

## Context

---
## Outputs

---
## Environment

---
## Support Notes
```dataview
TABLE
FROM "Atlas/Support Notes - Project"
WHERE project = this.file.link
```
---
## Quick Start

Something that could be brought up quickly in a surprise meeting
Name of vietnamese restaurant
Post to put on LinkedIN
Link to resume
- Add this paper if not on there: https://pubmed.ncbi.nlm.nih.gov/37205709/
Set up quarterly resume reviews

## Remove Bear from laptop
1. Log out of Cloud 
2. Remove the App
3. Remove local files
   It sounds like backblaze probably does not back up the Library folder (something to revisit if I ever need to get a new laptop), but just in case, this is how I would remove the data (mostly worried about my personal notes)
   ```
   rm -r /Users/aweber/Library/Group\ Containers/9K33E3U3T4.net.shinyfrog.bear/Application\ Data/Local\ Files/
   ```

