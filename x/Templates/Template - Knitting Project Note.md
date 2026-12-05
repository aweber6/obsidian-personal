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
area: [[Knitting]]
effort:
---

## Pattern

---
## Yarn

---
## Needle Size(s)

---
## Gauge
**Pattern**
**Actual**

---
## Techniques

---
## Notes


<%*
// Auto-move to Projects folder
await tp.file.move("Execution/Projects/" + tp.file.title);
%>