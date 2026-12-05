---
up:
  - "[[Skill Map]]"
related:
  - "[[skills-janitor]]"
created: 2026-05-08
collections:
  - "[[Skills]]"
rank: 3.9
status: Active
system:
  - "[[Janitor System]]"
triggers:
  - cascade
  - cascade this
  - cascade this rename
  - cascade the rename
  - I renamed X cascade it
  - update all references to
  - find every reference to
  - propagate this rename
  - percolate this
  - percolate
dependencies: []
name: cascade
description: |
  Propagate a name change throughout the Ideaverse after a file rename. Searches every reference — wiki-links in body text, YAML frontmatter values (up, related, dependencies, name, system, collections), path strings, and scheduled task prompts in Cowork. Distinguishes references that should update (live notes, the renamed file's own frontmatter, the Skill Map registry, active task prompts) from references intentionally left alone (Obsidian's workspace.json which auto-rewrites, dated history files which are historical record). Always reports findings and waits for approval before editing. Use whenever a note, skill, or map has been renamed and every reference to it should follow. Legacy trigger word "percolate" also fires this skill.
updated: 2026-05-10
---

# Cascade

After a rename, every reference downstream should follow. This skill finds them all and updates them — without touching history.

## When to use

Triggered after a file rename when references across the vault still point at the old name. Common cases:

- A skill's filename or `name:` field changed
- A Map of Content was renamed
- A note in `Atlas/` got tightened (e.g., dropped a trailing "s")
- The path to a file changed because it moved folders

If the user says "cascade this," "cascade the rename," "I renamed X — update the references," "percolate this" (legacy phrasing), or any variation — fire this skill.

## Inputs to gather

- **Old name** — the prior filename or label
- **New name** — what it's now called
- **Optional scope** — vault-wide by default; a subfolder if the user specifies

If old-or-new is unclear, ask before searching.

## Workflow

### 1. Search every reference

Run targeted greps for:

- **Wiki-links** — `[[old-name]]`, `[[old-name|alias]]`, `[[old-name#header]]`
- **YAML values** — anywhere `old-name` appears in frontmatter (`up`, `related`, `dependencies`, `name`, `system`, `collections`)
- **Path strings** — `/AIOS/Skills/old-name`, `/Atlas/.../old-name`, etc.
- **Scheduled task prompts** — scan via `mcp__scheduled-tasks__list_scheduled_tasks` for any prompt referencing the old name

### 2. Group findings

Sort every hit into one of two buckets:

- **To update** — active notes, the renamed file's own frontmatter, the Skill Map registry, scheduled task prompts
- **Intentionally left alone** — with the reason stated:
	- `.obsidian/workspace.json` — auto-rewrites on next workspace save
	- Dated daily logs in `{daily notes folder}` and `AIOS/History/` — historical record, revisionism risk
	- Retired or archived notes (`status: Retired`) — frozen by intent

### 3. Report before editing

Show the user:

- Old → new
- Files to update (count + path list)
- Files left alone (path + reason)
- Any unrelated drift spotted while searching (e.g., one-liners out of sync with the canonical description) — flagged separately, not fixed in this pass

### 4. Apply on approval

Edit the "to update" set. Use exact-string replacements. Verify each edit landed.

### 5. Final report

Confirm what landed, what was skipped, and surface drift for a follow-up pass.

## Output

A short summary in chat (no file written by default):

```
Cascade: old-name → new-name

Updated (N files):
- path/to/file.md — wiki-link in body
- AIOS/Maps/Skill Map.md — path entry + one-liner
- ...

Left alone (M files):
- .obsidian/workspace.json — auto-managed
- {daily notes folder}/2026-XX-XX.md — historical record

Unrelated drift spotted (optional):
- ...
```

## Rules

- **Show before editing.** The user's standing rule on existing files applies. Always present the change list before applying.
- **Never edit dated history files.** `{daily notes folder}` and `AIOS/History/` daily logs are historical record. Per the user's stated revisionism-risk rule.
- **Never edit `.obsidian/workspace.json`.** Obsidian rewrites it automatically.
- **Don't fix unrelated drift in the same pass.** Surface it. Let the user decide whether to address it separately.
- **Preserve aliases.** A wiki-link like `[[old-name|My Display Text]]` becomes `[[new-name|My Display Text]]` — don't drop the display text.
- **Mind YAML quoting.** `up: "[[old-name]]"` keeps its quotes; bare values stay bare.

## Edge cases

- **Old name is a fuzzy substring of unrelated text** (e.g., renaming `MOC` would also match `MOCs`). Default to whole-token matching; show ambiguous matches and ask before editing.
- **Renamed file's own frontmatter is stale.** The file's own `name:` field must match its filename. Update it as part of the cascade.
- **Skill rename.** Two extra spots to update beyond body references: the renamed skill's own `name:` field, and both Skill Map entries (one-liner + Expanded List).
- **Scheduled task references the old name in its prompt.** Update via `mcp__scheduled-tasks__update_scheduled_task` after approval.
- **Cross-vault references** (e.g., a team or shared vault linking back to the main vault). Out of scope by default — flag for manual handling.
