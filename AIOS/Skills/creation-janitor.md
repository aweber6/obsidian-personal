---
up:
  - "[[Skill Map]]"
related:
  - "[[creation-builder]]"
  - "[[skills-janitor]]"
created: 2026-05-11
collections:
  - "[[Skills]]"
rank: 3.5
status: Active
system:
  - "[[Janitor System]]"
triggers:
  - creation janitor
  - audit templates
  - check vault map creation
  - templates drift
  - are my templates in sync
  - update the vault map creation
  - what templates are missing from the vault map
  - clean up the vault map creation
dependencies: []
name: creation-janitor
description: Audits the Creation half of the Vault Map (the "# How to Create Notes Properly" section) against the actual templates folder. Catches drift in three directions — template-side (real templates not in any table), registration-side (table rows referencing template files that don't exist), and convention drift (Special Note Creation Rules altered, "always read the template file" principle missing). Reports first, fixes safe drift on approval, surfaces judgment calls. Run after templates folder changes or as periodic hygiene.
updated: 2026-05-11
---

# Creation Janitor

Scan the templates folder. Diff against the Vault Map's Creation section. Report drift. Fix on approval.

The templates folder is the source of truth. The Vault Map's Creation section is the manual — reconciled *to* the templates, never the other way.

## When to use

- After a batch of template renames, additions, or deletes.
- After running [[creation-builder]] (when the rebuild sibling has been manually merged back into the live Vault Map and you want to verify nothing drifted in transit).
- As a periodic hygiene pass when the Vault Map's Creation feels stale.

If only one or two templates have changed, spot-fix the Vault Map manually. The janitor earns its keep when several templates have moved at once.

## Inputs to gather

- **Scope** — templates folder default (typically `x/Templates/`). The user can override if templates live elsewhere.
- **Mode** — *report* (default) or *report + fix on approval*.

## Workflow

### 1. Scan the templates folder

`ls` the templates folder root + 1 level deep. Capture:

- All `.md` files at the root level
- Any subfolder names (e.g., `Master Keys/`, `Reviews/`, `Special/`) and their `.md` contents
- Skip empty stubs, archive folders (`_archive/`, `.trash/`), backup files (`*.bak`)

### 2. Template-side checks (real templates not in any table)

For each template found, check whether it appears in ANY of the Vault Map's tables:

- `## AIOS/History Note Types` table
- `## Ideaverse Note Types` table
- `## In-note Views (Embeddable Snippets)` table (if present)
- `## Other Templates Available` table

A template absent from all tables is undocumented drift. Surface for table-assignment decision.

### 3. Registration checks (table rows pointing at missing files)

For each row across all tables, verify the referenced template file exists.

- **Phantom template reference** — table row says `Blog Template.md` but file doesn't exist. Surface for user decision (drop row or restore template?).
- **Filename mismatch** — table row says `Areas Template.md` but actual file is `Areas Template (AOE).md`. Flag — the row's Template column needs updating.

### 4. Convention drift

Check that the Note Creation section's bright-line rules are intact:

- **The four canonical Special Note Creation Rules** are still present and unedited:
  - NEVER add tags
  - Include the user's verbatim transcript in notes
  - Calendar files must have timestamped filenames
  - Always `ls` the full directory tree before placing a file
- **"Always read the template file before instantiating it"** principle still in Note Creation. Catches if the line was accidentally removed.
- **Note Creation principles** include the required YAML fields (`up`, `related`, `created`, `collections`). Surface drift if any are missing from the principles list.

User-custom rules below the canonical four are fine; the canonical four should not be edited or removed.

### 5. Table integrity & structure

- **Column headers match the canonical shape:**
  - AIOS/History: Note Type | Template | Syntax
  - Ideaverse: Note Type | Template | Location
  - In-note Views: Template | Purpose
  - Other Templates: Template | Purpose | Notes
- **Sub-section order matches the standard:** Note Creation → AIOS/History → Ideaverse → In-note Views → Other Templates → footer.
- **In-note Views table present** — recent Vault Map standard places these as their own H2 before Other Templates. If In-note View templates exist on disk but the table is missing, flag.

### 6. Report

Output a markdown report to chat (no file written by default):

```
# Creation Janitor Report — YYYY-MM-DD

Templates scanned: N (root: A, subfolders: B)
Documented in Vault Map: P across Q tables

## Template-side issues (real templates not in any table)
- `New Template.md` — exists but not documented in any table
- ... (or "none")

## Registration drift (table rows pointing at missing files)
- Ideaverse row "Blog draft" references `Blog Template` — file not found
- ... (or "none")

## Convention drift
- Four canonical Special Note Creation Rules — all present and unedited
- "Always read the template file" principle — present
- ... (or list missing)

## Table integrity & structure
- All tables have canonical column headers
- Sub-section order matches standard
- In-note Views table — present
- ... (or list issues)

## Health
[One line: "in sync" or "N issues across the Creation section."]
```

Wait for the user's approval before fixing anything.

### 7. Fix (on approval)

Apply only safe fixes:

- **Add undocumented templates to "Other Templates Available"** with placeholder rows: `| \`New Template.md\` | *(purpose pending — annotate manually or re-run creation-builder)* | |`. AI doesn't know which table a new template should be in; default to Other Templates for safety.
- **Update stale filenames** in table rows when the underlying template was clearly renamed and the new file is detectable (e.g., `Areas Template.md` → `Areas Template (AOE).md` when the latter is the only Areas-flavored template present).

**Surface but do NOT auto-fix:**

- Phantom template references — user decides whether to drop the row or restore the template file.
- Which table a new template belongs in — judgment call, user picks.
- Edits to the four canonical Special Note Creation Rules — surface as a hygiene fail, don't restore without explicit user approval.
- Missing "Always read the template file" principle — surface, don't auto-restore (user may have intentionally rewritten the section).
- Missing In-note Views table when In-note View templates exist — propose, don't auto-create.

## Output

Default: a chat report only. No file writes. Fix step writes only to the Vault Map's Creation section.

If the user wants the report saved as a dated artifact, write it to `/AIOS/History/YYYY-MM-DD Creation Janitor Report.md` per the Vault Map convention.

## Rules

- **Templates folder is the source of truth.** Never delete a template to make the Vault Map happy.
- **Read first, write second.** Always show the report before any change.
- **Don't fix what needs human judgment.** Phantom refs, table-assignment for new templates, convention edits — all need user input.
- **Be specific.** Name the template, name the table, name the row. "Templates out of sync" is useless; "Ideaverse row 'Blog draft' references `Blog Template` — file not found in `x/Templates/`" is useful.
- **Skip phantom templates.** Empty stubs, `.bak` files, `_archive/` contents don't get audited.
- **Stay in the Creation lane.** Never touch the Navigation section, Cross-Ideaverse section, or Unsorted section.
- **No phantom links.** Don't introduce new wiki-links to notes that don't exist.

## Edge cases

- **Templates folder at non-standard location.** Confirm with user before scanning.
- **Templates moved into a new subfolder** that the Vault Map's existing tables don't reflect. Surface — user decides whether to add a sub-table or list inline.
- **Template renamed AND moved AND reformatted.** Multiple drift directions — flag each separately, let user decide whether to treat as rename (cascade) or as new template.
- **Vault Map's Creation section missing entirely.** Defer to [[creation-builder]] for initial build.
- **Two templates with identical purpose.** Flag duplicate — user decides which is canonical.
- **In-note Views table missing but In-note View templates exist on disk.** Recent Vault Map standard places these as their own H2 before Other Templates. Surface — may indicate older Vault Map shape that needs upgrading.
- **A row's Template column references a template inside a subfolder.** Verify the subfolder path is included (e.g., `Reviews/Weekly Template.md`, not just `Weekly Template.md`).
