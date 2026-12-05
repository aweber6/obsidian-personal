---
up:
  - "[[Skill Map]]"
related:
  - "[[navigation-builder]]"
  - "[[skills-janitor]]"
created: 2026-05-11
collections:
  - "[[Skills]]"
rank: 3.6
status: Active
system:
  - "[[Janitor System]]"
triggers:
  - navigation janitor
  - audit navigation
  - check vault map navigation
  - vault map navigation drift
  - folder drift
  - are my folders in sync
  - update the vault map navigation
  - what folders are missing from the vault map
  - clean up the vault map navigation
dependencies: []
name: navigation-janitor
description: Audits the Navigation half of the Vault Map (the "# How to Navigate your Folder Structure" section) against the actual vault folder structure. Catches drift in three directions — folder-side (real folders not documented in Navigation), registration-side (Navigation rows pointing at folders that no longer exist), and convention drift (read-only / inbox flags that don't match reality, framework drift). Reports first, fixes safe drift on approval, surfaces judgment calls. Run after folder reorganization or as periodic hygiene.
updated: 2026-05-11
---

# Navigation Janitor

Scan the vault's folders. Diff against the Vault Map's Navigation section. Report drift. Fix on approval.

The vault's actual folder structure is the source of truth. The Vault Map's Navigation section is the manual — reconciled *to* the folders, never the other way.

## When to use

- After a batch of folder renames, additions, or deletes.
- After running [[navigation-builder]] (when the rebuild sibling has been manually merged back into the live Vault Map and you want to verify nothing drifted in transit).
- As a periodic hygiene pass when the Vault Map's Navigation feels stale.

If only one or two folders are known to have changed, spot-fix the Navigation manually. The janitor earns its keep when several folders have moved at once.

## Inputs to gather

- **Scope** — vault-wide by default. The user can scope to a single root folder (e.g. "just `Atlas/`") if a partial audit is preferred.
- **Mode** — *report* (default) or *report + fix on approval*.

## Workflow

### 1. Scan the vault folder structure

`ls` the vault root + one level deep. Capture:

- All root-level folders (skip dotfolders: `.obsidian/`, `.trash/`, `.git/`, `.tangent/`, `.claude/`, etc.)
- All subfolders one level deep
- Any deeper paths the Vault Map's Navigation already documents (e.g., `Efforts/Projects/{Active, Simmering, Sleeping}`) — recurse only to the depths already documented

### 2. Folder-side checks (real folders not documented)

For each folder in the real vault, check whether the Navigation section mentions it.

- **Missing from Brief Overview** — a root folder exists but isn't in the flat list at the top of Navigation.
- **Missing from Expanded Overview** — a subfolder exists but isn't in the nested list.
- **Folder count drift** — Navigation says "(~176 items currently)" but the folder now has 250 items. Surface, but don't auto-correct (counts are illustrative, not load-bearing).

### 3. Registration checks (documented folders that don't exist)

For each folder mentioned in the Navigation section, verify it exists on disk.

- **Missing folder** — Navigation lists `Atlas/OldThing/` but no such folder exists. The folder was renamed/deleted, or Navigation has a phantom reference. Surface for user decision.
- **Path mismatch** — Navigation says `x/Templates/` but on disk it's `x/templates/` (case mismatch on case-sensitive filesystems). Flag.

### 4. Convention drift

Check that the `## Conventions` sub-section still reflects reality:

- **Read-only flags** — folders flagged `[read-only for AI]` should still exist. If they were renamed or moved, the flag is now orphaned.
- **Inbox flags** — the inbox's actual folder should still be present and match the flagged path.
- **Naming gotchas** — surface for review but don't auto-validate. These are judgment calls (e.g., the user's note about `x/z/` being an old Evernote archive).
- **"New since last update" notes** — if any folders are still listed as "new," check whether they've now been confirmed (intentional) or removed.

### 5. Framework drift

If the Navigation section declares a framework, verify the framework's canonical folders are all present:

- **LYT ACE** — `+`, `Atlas`, `Calendar`, `Efforts`, `x` (with optional `AIOS`)
- **Johnny Decimal** — at least some numbered folders (`10-19_*`)
- **PARA** — `Projects`, `Areas`, `Resources`, `Archive`
- **Karpathy Wiki** — flat folder of concept notes

If a canonical folder is missing, flag — the framework declaration may need to be updated, or the missing folder may need to be restored.

### 6. Report

Output a markdown report to chat (no file written by default):

```
# Navigation Janitor Report — YYYY-MM-DD

Folders scanned: N root, M subfolders
Documented in Navigation: P

## Folder-side issues (real folders not in Navigation)
- `Atlas/NewThing/` — exists but not documented
- `Efforts/Projects/Hibernating/` — exists but not in Expanded Overview
- ... (or "none")

## Registration drift (documented folders that don't exist)
- Navigation lists `Atlas/OldThing/` — folder not found on disk
- ... (or "none")

## Convention drift
- Read-only flag for `Calendar/Days/` — flag still valid
- Inbox flag for `+/` — flag still valid
- ... (or list issues)

## Framework drift
- LYT ACE framework declared; all canonical folders present
- ... (or list missing)

## Health
[One line: "in sync" or "N issues across the Navigation section."]
```

Wait for the user's approval before fixing anything.

### 7. Fix (on approval)

Apply only safe fixes:

- **Add missing folders to the Expanded Overview** as placeholder rows: `- \`Atlas/NewThing/\` — *(annotation pending — re-run navigation-builder or annotate manually)*`. Brief Overview is human-curated at the root level; don't auto-add to it.
- **Update folder counts** in parenthetical comments (`(~176 items)` etc.) to current counts where the Navigation includes them.

**Surface but do NOT auto-fix:**

- Removed folders — needs user judgment (drop the row, archive note, or restore the folder?).
- Convention flag drift — needs user judgment (re-flag with new path, drop the flag, or revise convention?).
- Framework drift — major signal; user decides whether to declare a new framework or restore the missing folder.
- Phantom path mismatches that aren't obvious renames — surface for user.

## Output

Default: a chat report only. No file writes. Fix step writes only to the Vault Map's Navigation section.

If the user wants the report saved as a dated artifact, write it to `/AIOS/History/YYYY-MM-DD Navigation Janitor Report.md` per the Vault Map convention.

## Rules

- **Folders are the source of truth.** Never delete a folder to make the Vault Map happy.
- **Read first, write second.** Always show the report before any change.
- **Don't fix what needs human judgment.** Removed folders, convention changes, and framework drift all need user input.
- **Be specific.** Name the folder, name the section, name the issue. "Navigation out of sync" is useless; "Navigation's Expanded Overview lists `Atlas/Dots/` — folder not found on disk" is useful.
- **Skip dotfolders.** `.obsidian/`, `.trash/`, `.git/`, `.tangent/`, `.claude/`, etc. are never audited.
- **Stay in the Navigation lane.** Never touch the Creation section, Cross-Ideaverse section, or Unsorted section.
- **No phantom links.** Don't introduce new wiki-links to notes that don't exist.

## Edge cases

- **Folder reorganization mid-run.** If the vault has folders matching both the new path AND the old path (after a partial move), surface both — let the user complete the move before auto-fixing.
- **Vault Map missing entirely.** Out of scope — defer to [[navigation-builder]] for the initial build.
- **Navigation section missing from Vault Map.** Same — defer to navigation-builder.
- **Folder name starts with underscore** (`_archive/`, `_temp/`). Treat as user-managed scratch — surface for flag decision but don't auto-add.
- **Deep subfolder added** that the Vault Map's original scan didn't recurse into. Surface — user decides whether to recurse the Navigation deeper or leave at root + 1.
- **Folder mentioned in Conventions but moved.** Flag for user to update the convention reference.
- **Multiple frameworks claimed** (e.g., ACE + Johnny Decimal both present). Surface — likely a mid-migration state.
