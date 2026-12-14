<%*
// Nickname = text in parentheses at the start of the title, lowercased
const title = tp.file.title;
const nicknameMatch = title.match(/^\(([^)]+)\)(.*)$/);
const nickname = nicknameMatch ? nicknameMatch[1].toLowerCase() : "";
const newTitle = nicknameMatch ? `(${nickname})${nicknameMatch[2]}` : title;

// Next project-id: highest existing P#### in Execution/Projects, plus 1
let maxId = 0;
for (const f of app.vault.getMarkdownFiles()) {
  if (!f.path.startsWith("Execution/Projects/")) continue;
  const id = app.metadataCache.getFileCache(f)?.frontmatter?.["project-id"];
  const m = typeof id === "string" ? id.match(/^P(\d{4})$/) : null;
  if (m) maxId = Math.max(maxId, parseInt(m[1], 10));
}
const projectId = `P${String(maxId + 1).padStart(4, "0")}`;

// Slug: lowercase nickname, spaces to underscores, plus _P####
const slugBase = (nickname || title.toLowerCase()).replace(/\s+/g, "_");
const slug = `${slugBase}_${projectId}`;

// Create a Things 3 tag "PA: {slug}" nested under the PERSONAL tag
const { execFile } = require("child_process");

const thingsScript = `
on run argv
  set tagName to "PA: " & item 1 of argv
  tell application "Things3"
    if not (exists tag "PERSONAL") then error "Parent tag PERSONAL not found in Things"
    if not (exists tag tagName) then
      set newTag to make new tag with properties {name:tagName}
      set parent tag of newTag to tag "PERSONAL"
    end if
  end tell
  return tagName
end run
`;

try {
  const createdTag = await new Promise((resolve, reject) => {
    execFile("osascript", ["-e", thingsScript, slug], (err, stdout, stderr) =>
      err ? reject(stderr || err.message) : resolve(stdout.trim())
    );
  });
  new Notice(`Things tag ready: ${createdTag}`);
} catch (e) {
  new Notice(`Couldn't create Things tag: ${e}`, 8000);
}
-%>
---
home: "[[Home]]"
type: project
project-id: <% projectId %>
nickname: <% nickname %>
slug: <% slug %>
area:
  - "[[Visits]]"
effort: 
status: active
start-date: <% tp.date.now("YYYY-MM-DD") %>
end-date: 
order:
visit-start:
visit-end:
visitors:
---

>[!Done]+ Tasks
>![[project tasks.base]]

---

## Flights
### Arrival
* Airline:
* Airport: 
* Date:
* Arrival Time:
* Flight #: 

### Departure
* Airline:
* Airport: 
* Date:
* Departure Time:
* Flight #: 

## Itinerary

| Day   | Plan | Notes |
| ----- | ---- | ----- |
| Day 1 |      |       |
| Day 2 |      |       |
## Places to Visit

## Before Visitors Checklists

- [ ] Wash Bedding
- [ ] Wash Towels
- [ ] Make Bed
- [ ] Clean Guest Bedroom
- [ ] Set out Towels
- [ ] Buy Flowers
- [ ] Put together care basket

---

## Notes

>[!cite] Supporting Notes
>```dataview
>TABLE
>FROM "Atlas/Support Notes - Project"
>WHERE type = "project-support" AND project = this.file.link
>```

<%*
// Auto-move to Projects folder, with the nickname lowercased in the title
await tp.file.move("Execution/Projects/" + newTitle);
-%>

