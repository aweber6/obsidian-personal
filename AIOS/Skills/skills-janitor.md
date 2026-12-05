---
up:
  - "[[Skill Map]]"
related:
  - "[[skill-builder]]"
  - "[[cascade]]"
created: 2026-04-11
collections:
  - "[[Skills]]"
rank: 3.7
status: Active
system:
  - "[[Janitor System]]"
triggers:
  - janitor
  - skills janitor
  - audit skills
  - check skills
  - are my skills in sync
  - skill health check
  - update the skill map
  - what skills are missing from the map
  - reconcile skills
  - skill drift
  - clean up the skills
dependencies: []
name: skills-janitor
description: Audits the skill files in /AIOS/Skills/ against the Skill Map and against the schema defined by skill-builder. Catches drift in three directions — file-side (frontmatter wrong, name field doesn't match filename, phantom links), registration-side (skill not in the Skill Map's two H1 sections, path string stale, retired skill still listed), and orphan-side (Skill Map links pointing at deleted skill files). Reports first, fixes on approval, never auto-edits frontmatter without surfacing.
updated: 2026-05-10
---

# Skills Janitor

Scan the skill files. Diff against the Skill Map and the skill-builder schema. Report drift. Fix on approval.

The skill `.md` files in `/AIOS/Skills/` are the source of truth. The Skill Map is the registry — reconciled *to* the files, never the other way. The skill-builder is the schema — every skill should validate against it.

## When to use

- After a batch of renames, deletes, or new skill creation (today's work is the canonical example).
- After running [[cascade]] on a skill rename, to catch anything cascade missed.
- As a periodic hygiene pass when the Skill Map starts feeling out of date.

If the Skill Map's drift is suspected to be small (one or two skills), spot-fix it manually. The janitor earns its keep when there are several skills to check at once.

## Inputs to gather

- **Scope** — vault-wide by default. The user can scope to a single system (e.g. "just the Janitor System") for a partial audit.
- **Mode** — *report* (default) or *report + fix on approval*.

## Workflow

### 1. Scan the skill files

Read every `.md` in `/AIOS/Skills/`. Skip files starting with `_` (drafts) or ending in `_OG` (frozen originals). For each file, extract the frontmatter and parse:

- `name`
- `up`
- `status`
- `system`
- `triggers`
- `description`
- `dependencies`

Note any file that fails to parse (malformed YAML).

### 2. File-side checks

For each parsed skill, check:

- **Filename matches name field.** `name: collator` must live in `collator.md`. Mismatch means a half-finished rename.
- **`up:` points at `[[Skill Map]]`.** Per skill-builder. Capitalized, with quotes, no kebab-case.
- **`description:` is non-empty.** This is the load-bearing field — a vague or missing description means a silent skill.
- **`status:` is one of** `Active`, `Draft`, `Retired`. Anything else is drift.
- **All wiki-links in frontmatter resolve.** Every `[[X]]` in `up`, `related`, `system`, `dependencies`, `collections` must point at a file that exists in the vault. No phantom links — per the user's standing rule.

### 3. Registration checks (skill ↔ Skill Map)

Read `/AIOS/Maps/Skill Map.md`. For each active skill, check that it appears in **both** H1 sections:

- **`# Skills grouped by System (with one-liners)`** — a `[[skill-name]]:` line under the right system subsection.
- **`# Skills as Expanded List`** — a full block with `Description`, `Triggers`, `Dependencies`, `Path`.

> **The one-liner section is the source of truth.** The user maintains it manually as they work. The Expanded List lags behind. When the two disagree on system placement or which skills exist, the one-liner section wins. Use it as the canonical view of what *should* be in the Expanded List.

> **Placeholder skills in the one-liner section are NOT orphans.** The one-liner section is the user's working space — they file works-in-progress there before the skill files exist. A wiki-link to a not-yet-existing skill in the one-liner section is a planned skill, not drift. **Marker convention:** a 🚧 emoji (or similar WIP marker) next to the wiki-link signals an in-progress skill. If the marker is present, treat the link as planned and skip the no-phantom-link check. If the marker is absent and the linked file doesn't exist, surface it gently — but assume the user's intent is "planned" unless context says otherwise. The Expanded List has stricter rules; entries there should point at real files.

For each registered skill, also check:

- **Right system subsection.** A skill with `system: [[Janitor System]]` should be filed under "Keep things working" in both H1s. **If the one-liner section files a skill differently than its `system:` field claims, flag both — the one-liner wins, but the skill's `system:` field may need to update to match.**
- **Path string accuracy.** The Expanded List's `**Path**: /AIOS/Skills/foo` must match the actual file path. Mismatched paths are a tell of a half-finished rename.
- **Retired skills not in active sections.** A `status: Retired` skill that's still listed in the live system subsections is a hygiene fail. (Retired skills can stay in the file, but should be visibly demoted or moved to an archive section if one exists.)
- **Expanded List trailing the one-liner.** If a skill exists in the one-liner section but is missing from the Expanded List, flag it for addition. The reverse — Expanded List entries with no one-liner counterpart — are likely leftovers from deletes and should be flagged for removal.

### 4. Reverse / orphan checks

For every wiki-link in the Skill Map that points at a skill (i.e. `[[skill-name]]` under any system), check that `/AIOS/Skills/skill-name.md` exists. Orphan links — pointing at deleted skill files — get flagged for removal.

### 5. Report

Output a markdown report to chat (no file written by default):

```
# Skills Janitor Report — YYYY-MM-DD

Skills scanned: N (Active: A, Draft: D, Retired: R)

## File-side issues
- skill-name.md — name field doesn't match filename (says "old-name")
- skill-name.md — phantom link in `related:` to [[deleted-thing]]
- skill-name.md — description field is empty
- ... (or "none")

## Registration drift
- skill-name — missing from Skill Map H1 #1 (one-liners)
- skill-name — missing from Skill Map H1 #2 (Expanded List)
- skill-name — wrong system subsection (filed under X, should be Y)
- skill-name — Path string stale: says `/AIOS/Skills/old-path`, actual `/AIOS/Skills/new-path`
- ... (or "none")

## Orphan links
- Skill Map links to [[deleted-skill]] but no file exists
- ... (or "none")

## Health
[One line: "in sync" or "N issues across M skills."]
```

Wait for the user's approval before fixing anything.

### 6. Fix (on approval)

Apply only the safe fixes:

- **Add missing skills to the Skill Map** — file under the right system in both H1 sections, using the format documented in [[skill-builder]].
- **Update stale Path strings** in the Expanded List to match the actual file location.
- **Remove orphan wiki-links** from the Skill Map (only the link entries, not surrounding context).
- **Move misfiled skills** to the right system subsection.

**Surface but do NOT auto-fix:**

- Filename ↔ `name` field mismatches — a rename should go through [[cascade]], not the janitor.
- Phantom links in skill frontmatter — the janitor doesn't know what the user meant; surface for manual fix.
- Empty descriptions — these need human judgment about what the skill actually does.

## Output

Default: a chat report only. No file writes. Fix step writes only to the Skill Map.

If the user wants the report saved as a dated artifact, write it to `/AIOS/History/YYYY-MM-DD Skills Janitor Report.md` per the Vault Map convention.

## Rules

- **Skill files are the source of truth.** Never edit a skill file to make the Skill Map happy.
- **Read first, write second.** Always show the report before any change.
- **Don't fix what needs human judgment.** Filename renames go through [[cascade]]; missing descriptions need the user.
- **Be specific.** Name the skill, name the section, name the issue. "Skills out of sync" is useless; "collator.md `name:` says ideaverse-collator, file is collator.md" is useful.
- **Skip files starting with `_` or ending in `_OG`.** Drafts and frozen originals aren't audited.
- **Don't modify dated history files.** Per the standing revisionism rule.

## Edge cases

- **Skill in `Draft` status** — runs the file-side checks but skips registration checks. A draft skill doesn't need to be in the Skill Map yet.
- **Skill in `Retired` status** — flag if still in active sections; otherwise pass through.
- **Skill with no `system:` value** — should be registered under EXTRA or User Only in the Skill Map, per skill-builder's rule. Flag if registered elsewhere.
- **Skill Map subsection name doesn't match any skill's `system:` value** — surface as drift; the subsection may have been renamed without the skill files following.
- **Two skills with the same `name:` field** — flag as a hard conflict; one of them must rename.
