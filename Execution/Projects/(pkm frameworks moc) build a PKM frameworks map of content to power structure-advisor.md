---
home: "[[Home]]"
type: project
project-id: P0029
nickname: pkm frameworks moc
slug: pkm_frameworks_moc_P0029
status: discontinued
start-date: 2026-07-27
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

`[[structure-advisor]]` (a new proposal-only skill for extending vault structure) currently reasons only from `/AIOS/Maps/Vault Map.md` — it can tell you whether new content fits your existing ACE/PARA-hybrid shape, but it has no outside reference points to draw on when the answer is "no, it doesn't fit." The plan is to give it a second source to read from: a Map of Content summarizing other PKM frameworks (Zettelkasten, GTD, Johnny Decimal, digital gardens / commonplace books, PARA's Archive bucket, etc.), so proposals can borrow specific patterns instead of just stretching the existing containers.

Rather than hand-writing static framework summaries, the plan is to build that MOC using `[[sherpa]]` — which is a first-run for that skill in this vault (its MOC folder and transcript folder haven't been configured yet).

Paused here deliberately — this got bigger than a single sitting. Picking up cleanly requires: run Sherpa, then wire its output into structure-advisor.

## Outputs

- `[[structure-advisor]]` — the skill this MOC will feed. Already drafted and registered in the Skill Map; functional today, just missing this enhancement.
- PKM Frameworks MOC — not yet created. Will land at `Atlas/Maps/` once Sherpa is run (exact filename TBD at run time, based on however the topic gets framed in Sherpa's Q1).

## Quick Start

Re-entry checklist — pick up here:

1. **Run Sherpa for the first time.** It will ask its two setup questions before anything else — where MOCs live (default `Atlas/Maps/`) and where run transcripts go (default `AIOS/History/`). Confirm or override.
2. **In the same run, give it the topic:** PKM frameworks / personal knowledge management systems. Come with a rough answer ready for "what you already know" (PARA, Building a Second Brain, moved toward Nick Milo's LYT/ACE, currently a hybrid — project-oriented like PARA, containerized like ACE) and "what you don't know" (Zettelkasten, GTD's Areas of Focus, Johnny Decimal, digital gardens/evergreen notes — and specifically how any of them handle cross-cutting entities like a "People" category that doesn't belong to one Area/Effort/Project).
3. **Once the MOC exists**, edit `structure-advisor.md`:
   - Add the MOC's wiki-link under `dependencies:` in the frontmatter (same relationship `sherpa` has with `style-guide-MOC`).
   - In Phase 2 (Propose options), add a step: read the MOC and consider whether an outside pattern fits better than stretching the existing Atlas/Execution shape, before finalizing proposed options.
4. **Separate, non-blocking thread:** the old `(vault structure playbook) build vault structure change playbook` project (and its `PLAYBOOK - Vault Restructure` support note) are superseded by this AIOS-based approach. Not yet reflected anywhere — worth applying `status: discontinued` to that project (and any siblings in the same boat) when there's a spare moment. Doesn't block this project.

## Environment

Nothing external — vault-only work, no MCPs or outside tools involved.

## Support Notes
```dataview
TABLE
FROM "Atlas/Support Notes - Project"
WHERE project = this.file.link
```
