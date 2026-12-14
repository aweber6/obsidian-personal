---
home: "[[Home]]"
type: project
project-id: P0023
nickname: vault entry playbook
slug: vault_entry_playbook_P0023
status: discontinued
start-date: 2026-06-12
end-date:
area:
  - "[[Personal Workflows]]"
  - "[[AI Exploration]]"
effort: "[[Build Personal Vault AI Playbooks]]"
---

>[!Done]+ Tasks
>![[project tasks.base]]

---

## Context

Documents the process for adding new entries to the vault — including projects, efforts, areas, trips, visits, and doctor appointments. For each entry type, defines the required steps: creating the note from the correct template, filling in required properties, updating any parent notes or area maps, and ensuring the new entry surfaces correctly in Dataview queries.

Discontinued in favor of Link you Thinking AIOS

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
