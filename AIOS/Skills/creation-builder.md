---
up:
  - "[[Skill Map]]"
related:
  - "[[navigation-builder]]"
created: 2026-05-11
collections:
  - "[[Skills]]"
rank: 4.8
status: Active
system:
  - "[[AI OS Autobuilder System]]"
triggers:
  - build my vault map creation
  - set up vault map creation
  - run creation-builder
  - creation builder
  - map my templates
  - explain my templates to AI
  - refresh vault map creation
dependencies: []
name: creation-builder
description: |
  Builds the Creation half of the Vault Map (the "How to Create Notes Properly" section). Welcomes the user, verifies vault access, reuses an existing Vault Map rebuild sibling or creates one if none exists, then scans the templates folder (default `x/Templates/`) and drafts three tables — AIOS/History note types, common Ideaverse note types, and other available templates. Pairs with navigation-builder, which owns the Navigation half. Run after me-builder and (typically) navigation-builder. Installs the Special Note Creation Rules block verbatim (no tags, timestamped calendar files, etc.); the user can add custom rules on top. After approval, optionally merges the Creation section back into the original Vault Map (opt-in only) and removes the starter-vault "Notes for initial setup" callout as part of that merge. Does not touch the Navigation section, Cross-Ideaverse section, or Unsorted section.
updated: 2026-05-13
---

# Creation Builder

The user's templates folder already says how they create notes. Creation-builder reads it, asks a few targeted questions, and turns it into the Creation half of the Vault Map — the section that tells future-AI what templates to use, where new notes should land, and the rules to follow.

## User Q&A

A condensed source-of-truth record of setup choices. Tight bullets, one or two lines each. Persists across runs. Edit a bullet to update on the next run.

- **Templates folder path?** TK (default `x/Templates/`)
- **Destination file?** TK (default: reuse the Vault Map rebuild sibling from navigation-builder if one exists; otherwise create `Vault Map (YYYY-MM-DD rebuild).md` per Phase 0 logic)
- **How should table entries and folder descriptions be written?** TK (default: tight one-liners; alternative: warmer prose)

Per-template classification (which table does each template belong in?) is NOT asked upfront. AI proposes per template during Phase 3 — the user just reacts.

## When to use

Triggered when the user wants to populate or refresh the Creation half of their Vault Map — typically:

- After me-builder and navigation-builder have been run
- When new templates have been added to the templates folder
- When migrating into a fresh vault and starting over
- When the existing Creation section feels out of date

If the user says any of: "build my vault map creation," "set up vault map creation," "map my templates," "explain my templates to AI," "refresh vault map creation" — fire this skill.

## When NOT to use

- The templates folder is in flux. If the user is mid-reorganization of templates, wait — drafting tables that are about to change wastes effort.
- The user wants to update folder navigation. That's `[[navigation-builder]]`'s job.
- The user wants to add a single new template. Just add it manually; re-run creation-builder when several have accumulated.

## What gets built

The output lives inside the destination Vault Map file from Phase 0 (the rebuild sibling, ideally the same one navigation-builder used so both halves live together). Five sub-sections inside `# How to Create Notes Properly`, in this order:

1. `## Note Creation` — principles AND bright-line rules in a single bulleted list separated by a `- ---` list-divider. Top bullets cover principles (templates required, **always read the template file before instantiating it**, Base Template fallback, frontmatter rules for `up` / `related` / `created` / `collections`). Bottom bullets (under the divider) cover bright-line rules (no tags, verbatim transcript, timestamped calendar filenames, ls before placing). One bulleted list — no separate H3 header.
2. `## AIOS/History Note Types` — table for AI-generated timestamped notes. Columns: Note Type | Template | Syntax.
3. `## Ideaverse Note Types` — table for the user's everyday note types. Columns: Note Type | Template | Location.
4. `## In-note Views (Embeddable Snippets)` — table for embeddable view snippets (not for note creation). Columns: Template | Purpose. Placed BEFORE Other Templates Available so the long catch-all junk-drawer stays at the bottom.
5. `## Other Templates Available` — table for every template NOT represented in the previous tables. Columns: Template | Purpose | Notes.

Plus a footer that closes the Vault Map and gestures toward the Skill Map (and reminds AI that behavioral rules live in `me.md`).

## What does NOT get built

- The `# How to Navigate your Folder Structure` section — owned by `[[navigation-builder]]`
- The `# How to interact with other Ideaverses` section — owned by the user
- The `# Unsorted` section — left alone
- The header / links table at the top — only updated if missing or stale; otherwise untouched

## Workflow

### Phase 0 — Welcome & destination file

**Mandatory first step.** Before scanning, before asking, before anything else: give the user a warm welcome and lock down where the draft will be written. They're about to walk through a meaningful setup; the welcome reassures them what they're doing, the file gives them a real place on disk where they can watch progress accumulate.

**Welcome announcement template:**

> *"Hey there. You're about to help your AI assistant understand how you create new notes in your Ideaverse — what templates to use, where new notes should land, and the rules to follow.*
>
> *Most importantly, please ensure that this chat conversation has access to the main folder on your computer where your notes reside. That access is what lets creation-builder scan your templates folder and propose suggestions based on what it actually finds."*

**Then verify access** by listing the vault root. If access fails, pause and ask the user to grant folder access before continuing.

**Then resolve the destination file.** Three cases:

- **A rebuild sibling already exists** (e.g., from a recent navigation-builder run, like `Vault Map (YYYY-MM-DD rebuild).md`) — reuse it. The Creation half gets appended after the Navigation half so both live in one file. Most common case if navigation-builder ran recently.
- **A Vault Map exists but no rebuild sibling** — create a new sibling at `/AIOS/Maps/Vault Map (YYYY-MM-DD rebuild).md`. Never overwrite the existing Vault Map.
- **No Vault Map at all** — create one fresh at `/AIOS/Maps/Vault Map.md` with the starter scaffold below.

**Starter scaffold (only used when creating fresh, no existing Vault Map):**

````markdown
---
up:
  - "[[me]]"
related:
  - "[[Skill Map]]"
created: YYYY-MM-DD
collections:
---
This is your manual to navigate & work in your ideaverse.

> [!computer] [[me|me.md]] | **[[Vault Map]]** | [[Skill Map]]

- [[me|me.md]] – `/me.md` – Your briefing on who I am, how I think, and how to interact with me.
- [[Vault Map]] – `/AIOS/Maps/Vault Map` – Your manual to navigate & work in my ideaverse.
- [[Skill Map]] – `/AIOS/Maps/Skill Map` – All the defined skills you can utilize on my behalf.

# How to Create Notes Properly

*Creation-builder is mapping your templates now. Sections will populate as the draft assembles.*
````

**Then announce the destination:**

If reusing a rebuild sibling:
> *"Found the rebuild sibling from your navigation-builder run at `/AIOS/Maps/[filename]`. I'll append the Creation half to that same file so both halves of your Vault Map live in one place."*

If creating a new sibling:
> *"I've created a rebuild sibling at `/AIOS/Maps/Vault Map (YYYY-MM-DD rebuild).md` — your original Vault Map is untouched. The Creation half will be drafted there so you can compare or merge later."*

If creating fresh (no existing Vault Map):
> *"I've created a fresh Vault Map at `/AIOS/Maps/Vault Map.md`. Starting with the Creation half — navigation-builder can fill in the other half later."*

Only after Phase 0 completes — welcome delivered, access verified, destination file resolved and announced — does Phase 1 begin.

### Phase 1 — Setup

Now that the destination is locked, Phase 1 is a brief orientation. AI takes a first look at the templates folder, names what it sees in plain language, and confirms a couple of baseline choices before any deeper scanning begins. The per-template classification (which table each one belongs in) happens later in Phase 3 — never asked upfront.

**Open with a brief framing:**

> *"Let me take a quick look at your templates folder and share what I see at a high level. A couple small things to confirm before we go template by template."*

**Then deliver both findings in a single message.** Don't split them across turns; only one actively needs a response.

**1. Templates folder location.** Pattern-match against likely locations (`x/Templates/`, `Templates/`, `_templates/`, etc.). Announce conversationally:

> *"At a high level, your templates live in `x/Templates/` — I count [N] template files there. Sound right? If your templates live somewhere else, tell me where."*

**2. Writing style — how table entries and template descriptions will read.**

> *"I'll write brief one-line descriptions in tables in the Vault Map. This makes it fast to scan and easy to skim. If you'd prefer longer descriptions, say so. Otherwise, one-liners."*

Confirm-by-silence is fine for the style question. If the user says nothing or "default," go with one-liners.

### Phase 2 — Templates Scan

**2a. List the templates folder.**

Run `ls` on the templates folder. Capture:

- Every `.md` file at the root level
- Any subfolders (template categories) and their contents

Skip empty stubs and obviously archival files (e.g., `_archive/`, `.trash/`, `*.bak`).

**2b. Peek inside each template.**

For every template file, read:

- Filename (the strongest signal for purpose)
- YAML frontmatter (what fields the template scaffolds)
- The first 20 lines of body (any headers or placeholder text that signals purpose)

Note recurring patterns. A template's purpose is usually obvious from filename + contents combined.

**2c. Write a progress marker to the destination file.**

After the scan completes, update the destination file's `# How to Create Notes Properly` section with a brief progress marker so the user can see in the file that Phase 2 is done and Phase 3 is starting:

````markdown
*Phase 2 — templates scan complete. Found [N] templates across root + [M] subfolders. Phase 3 (tables + rules) coming next.*
````

This gives the user visible progress in the file as the work advances. After writing the marker, proceed directly to Phase 3. Don't interrupt with a "looks complete?" confirmation — anything missing or off will surface during Phase 4 (iterate).

**Important: do NOT cross-reference the user's existing finished Vault Map for classification hints.** A first-time user (or course student) typically won't have one — their Vault Map is what they're building right now. Cross-vault-map reconciliation is a separate janitorial concern, not a builder concern. Start from the templates folder, propose classifications fresh.

### Phase 3 — Build the tables & write the draft

**Build the full Creation section in one pass** — Note Creation principles, Special Note Creation Rules, three classification tables, In-note Views table, Other Templates table, and a footer — and write it directly into the destination file from Phase 0. The file is the workbench. The user reviews the draft IN the file, edits in place, and tells AI in chat what to fix. Never do line-by-line confirmation in chat.

**For each template, determine which table it belongs in:**

- **AIOS/History Note Types** — templates used for AI-generated timestamped notes (Daily Log, Briefing, Transcript). One template may serve multiple note types (e.g., `Daily Template.md` typically serves Daily Log, Briefing, and Transcript). Templates whose primary use is producing time-stamped notes that land in `AIOS/History/` belong here.
- **Ideaverse Note Types** — templates used for the user's everyday note creation (Daily, Project, Area, MOC, Meeting, Person, Concept, Work, Quote, etc.). One template per note type. These have a clear Location column for where new notes land.
- **In-note Views (Embeddable Snippets)** — templates that are NOT for note creation but are embeddable Base/dataview snippets dropped INSIDE existing notes (e.g., `In-note View - ACE.md`). Placed BEFORE Other Templates so the long junk-drawer stays at the bottom. Columns: Template | Purpose.
- **Other Templates Available** — every template NOT already represented in the tables above. Includes the Base Template, Templater variants, frontmatter add-ons, backups, Lorem fillers, Reviews subfolder, Special subfolder, Master Keys reference docs. Columns: Template | Purpose | Notes.

**For each template, propose a placement based on filename + contents.** If the purpose is genuinely unclear, place it in "Other Templates Available" with a `[purpose unclear — please describe]` note in the Notes column.

**Re-runs only:** If a rebuild sibling already has Creation-section draft content from a prior partial run of creation-builder, treat that content as in-progress drafts to refine — preserve any user edits verbatim, then add new templates discovered since. This applies to re-runs of creation-builder ONLY, NOT to pulling rows from the user's separate finished Vault Map.

**The Note Creation section** is a single bulleted list. Principles on top, then a `- ---` list-divider, then bright-line rules underneath. The bright-line rules install verbatim:

- NEVER add tags
- Include the user's verbatim transcript in notes. Short notes: near the top. Long notes: `# Transcript` at bottom.
- Calendar files must have timestamped filenames (e.g., `2026-03-05 Meeting Name.md`)
- Always `ls` the full directory tree before placing a file — check for subfolders

The user can add custom rules below the bright-line block. Never delete or rewrite the four canonical rules.

**Write the full draft to the destination file** under `# How to Create Notes Properly`. If a `# How to Navigate your Folder Structure` section already exists in the destination, place Creation AFTER it. If neither exists, place Creation at the natural top-of-content position (after the link table).

**Sub-section order inside `# How to Create Notes Properly` (the standard):**

1. `## Note Creation` — single bulleted list combining principles AND bright-line rules, separated by a `- ---` list-divider (no separate H3 header). Principles on top (templates required, always read the template file before instantiating, Base Template fallback, frontmatter rules). Rules underneath the divider (no tags, verbatim transcript, timestamped calendar filenames, ls before placing).
2. `## AIOS/History Note Types` — table
3. `## Ideaverse Note Types` — table
4. `## In-note Views (Embeddable Snippets)` — table; placed BEFORE Other Templates so the catch-all stays at the bottom
5. `## Other Templates Available` — table

**Footer.** End the Vault Map with a closing line + a reminder that behavioral rules live in `me.md` + a link to the Skill Map:

````markdown
---

End of Vault Map.

> [!important] **Behavioral rules live in `me.md`** — DO NOT REWRITE USER, no phantom links, ask before external actions, drop AI tropes, drop "real" as filler, janitorial links only. Read both files before acting.

Go to [[Skill Map]].
````

**Then hand off to the user for in-file review:**

> *"The Creation draft is in `[destination path]`. Open it, scan the three tables and the rules, and edit anything wrong directly in the file. Tell me in chat what's off — wrong table for a template, wrong description, missing template, custom rule to add — and I'll fix what I drafted. Or just say 'looks good' and we close out."*

Iteration happens in chat AFTER the user has reviewed the file. Specific diffs only — no line-by-line walks.

### Phase 4 — Iterate

After the draft is in the file (Phase 3), the user reviews in-file and tells AI in chat what's off. Iteration is diff-based, not line-by-line.

Common diff patterns and how AI responds:

- *"Wrong table for template X"* → AI moves X to the correct table and updates the file.
- *"Template X is missing"* → AI confirms X exists in the templates folder (or asks the user where it lives), then adds it to the appropriate table.
- *"Description of X is wrong"* → AI updates the description inline.
- *"Add a rule: [text]"* → AI appends the rule under the Special Note Creation Rules section as a user-custom addition (preserves the universal rules above it).
- *"Looks good"* → AI confirms the file is final, then proceeds to Phase 5 (merge offer). If the destination was a fresh `Vault Map.md` (no rebuild sibling — nothing to merge into), Phase 5 is skipped and the skill closes out cleanly.

Never re-write the whole draft in chat. Make targeted edits to the destination file based on the user's diffs.

### Phase 5 — Merge & cleanup (optional)

Only runs when Phase 0 reused or created a rebuild sibling (not when creation-builder built straight into a fresh `Vault Map.md`). Strictly opt-in — never assume the user wants AI to perform the merge, and never act on silence.

**After Phase 4 closes out, offer the merge plainly:**

> *"Want me to merge the Creation half from the rebuild into your original Vault Map, or would you rather handle it yourself?"*

Wait for an explicit yes or no. If the user gives a yes, proceed. If they decline or want to do it manually, confirm the rebuild file path so they can find it later, and drop the offer — don't re-ask. The initial-setup callout (if present) stays in place; the user can clean it up themselves after merging manually.

**If the user opts in:**

1. Read both files in full. The rebuild owns the Creation half (`# How to Create Notes Properly` — Note Creation principles, AIOS/History Note Types, Ideaverse Note Types, In-note Views, Other Templates Available, plus the footer).
2. In the original, replace the entire `# How to Create Notes Properly` section with the rebuild's version. Stop at the next top-level `#` heading.
3. Leave everything else in the original untouched: frontmatter, the header callout / links table, `# How to Navigate your Folder Structure`, `# How to interact with other Ideaverses`, `# Unsorted`, and any prose between sections that doesn't belong to Creation.
4. **Remove the initial-setup callout.** If the original Vault Map contains a `> [!NOTE]+ Notes for initial setup` callout block — the starter-vault setup checklist that references both `[[navigation-builder]]` and `[[creation-builder]]` — delete the entire callout block (every line beginning with `>`) along with the blank line that follows it. Creation-builder completing its merge is the signal that initial setup is done; the callout has served its purpose. If no such callout is present (older or non-starter vaults), skip silently.
5. Report back in chat with a 2–4 line summary: what was replaced, what was preserved, and whether the initial-setup callout was removed.
6. **Offer to delete the rebuild sibling.** Ask plainly: *"Want me to delete the rebuild sibling at `/AIOS/Maps/Vault Map (YYYY-MM-DD rebuild).md` now that both halves are merged into the original, or keep it as a dated snapshot?"* Wait for an explicit yes/no — don't delete on silence. If yes, delete the file. If no (or the user wants to keep it), confirm and close out. Either way, don't re-ask later in the conversation.

**Edge cases for merge:**

- **Original has no `# How to Create Notes Properly` heading.** Insert the section AFTER `# How to Navigate your Folder Structure` if present, or at the natural top-of-content position (after the link table) if not. Note the insertion in the chat summary.
- **Original's Creation section contains hand-written content not present in the rebuild** (custom rules the user added, extra tables, prose between sub-sections). Surface the diff in chat BEFORE overwriting — don't silently delete user-authored content.
- **Phase 4 hasn't actually closed out.** Don't merge a mid-iteration draft. The merge target is an approved rebuild.
- **User wants partial merge** ("merge only the new tables, keep my old rules"). Honor it — replace only the named sub-sections. Note what was kept.
- **Initial-setup callout is present but navigation-builder hasn't been run.** Still delete the callout on merge — opting into creation-builder's merge signals the user is past initial setup. The unticked nav-builder checkbox goes with the deletion; if the user wants nav-builder later, they can run it explicitly and re-add the callout (or not).

## Rules

- **Reaction over recall.** Never ask the user to enumerate templates or classify them upfront. Scan the templates folder, propose classifications, let them react.
- **DO NOT REWRITE USER.** When iterating on a prior creation-builder run's in-progress draft in the rebuild file, preserve any edits the user made verbatim — don't silently rewrite their wording. Does NOT apply to the user's separate finished Vault Map (cross-vault janitorial work is out of scope).
- **One file, one Vault Map.** Reuse the rebuild sibling if one exists from a prior navigation-builder run. Don't create twin rebuilds.
- **Templates folder is the primary input.** Peek inside before classifying — don't speculate from filename alone.
- **Skip phantom templates.** Empty stubs, archived templates, `.bak` files — don't include in any table.
- **Special Note Creation Rules install verbatim.** No editing the bright-line block. User adds custom rules underneath.
- **Show before saving.** Standard existing-file rule. Edit the destination file. The original Vault Map is only modified via the explicit Phase 5 merge — never silently.
- **Merge is opt-in.** Never edit the original Vault Map unless the user explicitly says yes to the Phase 5 merge offer. Silence is not consent.
- **Initial-setup callout cleanup.** On Phase 5 merge, delete the `> [!NOTE]+ Notes for initial setup` callout in its entirety if present. Don't tick checkboxes inside it — ticking the navigation-builder checkbox is `[[navigation-builder]]`'s job, not creation-builder's. Creation-builder either deletes the whole callout or leaves it alone.
- **Stay in the Creation lane.** Never touch the Navigation section, Cross-Ideaverse section, or Unsorted section — including during a Phase 5 merge. The initial-setup callout is the lone exception (and only to remove it whole, never to edit its contents).
- **No phantom links.** Per the universal rule: only wiki-link to notes that exist.

## Edge cases

- **No templates folder exists.** Phase 2a returns nothing. Ask the user where templates live. If they don't have a templates folder yet, build a minimal Creation section with just the Base Template row and the universal rules. Offer to create `x/Templates/` and a `Base Template.md` if they want.
- **Templates folder at a non-standard location.** Confirm in Phase 1 (the user's answer to the templates folder path question).
- **Multiple templates with the same purpose.** Flag the duplicate. Ask the user which is canonical; place the other in "Other Templates Available" with a note in the Notes column.
- **Template purpose unclear from filename and contents.** Place in "Other Templates Available" with `[purpose unclear — please describe]` in the Notes column. The user fills it in during Phase 4.
- **Re-run on an in-progress rebuild.** If the rebuild file already has Creation-section draft content from a prior partial run of creation-builder, read what's there as starting material. Preserve any user edits verbatim, then scan the current templates folder and add any new templates not yet in the tables. Do NOT cross-reference the user's separate finished Vault Map — that's a janitorial concern, not a builder concern.
- **Sub-foldered templates** (e.g., `x/Templates/Daily/`, `x/Templates/Project/`). Surface the sub-folder names in Phase 2a. Treat each template inside as its own row, but note the sub-folder in the Notes column.
- **Existing Vault Map has the Creation section, but it's stale.** Surface each existing row in Phase 3 as the proposed table entry — let the user keep, edit, or replace per row.

## First Run, Best Practice

Run creation-builder after me-builder and navigation-builder. Reuses navigation-builder's rebuild sibling so both halves of the Vault Map land in one file. The output is meant to be re-runnable — templates evolve, and the Creation section should evolve with them.
