<%*
// Extract nickname from title (text in parentheses at start) 
const title = tp.file.title; 
const nicknameMatch = title.match(/^\(([^)]+)\)/); 
const nickname = nicknameMatch ? nicknameMatch[1] : "";

// Create filesystem-safe folder name: {nickname}-YYMM 
const startDate = tp.date.now("YYYY-MM-DD"); 
const yymmSuffix = tp.date.now("YYMM"); 
const filesystemNickname = nickname.replace(/\s+/g, '_'); // Replace spaces with underscores 
const folderName = filesystemNickname ? `${filesystemNickname}-${yymmSuffix}` : "";
%>---
type: project
nickname: <% nickname %>
folder-name: <% folderName %>
status: active
start-date: <% tp.date.now("YYYY-MM-DD") %>
end-date: 
area:
effort:
---

## Context

---
## Outputs

---
## Quick Start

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

<%*
// Auto-move to folder
await tp.file.move("Execution/Projects/" + tp.file.title);
%>