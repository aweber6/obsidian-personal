---
up:
  - "[[Skill Map]]"
related:
  - "[[me-builder]]"
created: 2026-05-10
collections:
  - "[[Skills]]"
rank: 4.9
status: Active
system:
  - "[[AI OS Autobuilder System]]"
triggers:
  - build my vault map navigation
  - set up vault map navigation
  - run navigation-builder
  - navigation builder
  - map my folders
  - explain my folders to AI
  - refresh vault map navigation
dependencies: []
name: navigation-builder
description: |
  Builds the Navigation half of the Vault Map (the "How to Navigate your Folder Structure" section). Welcomes the user, verifies vault access, creates a destination file (or a dated rebuild sibling if a Vault Map already exists — never overwrites), then scans the vault root + one level deep and drafts a folder tree with one-line annotations per folder. After the user approves the draft, offers to merge the Navigation section back into the original Vault Map (opt-in only — never silent). Pairs with creation-builder, which owns the Creation half. Run after me-builder, once the vault has a settled folder structure. Re-run when folders change meaningfully. Default scan depth is root + 1; deeper folders only on explicit user request. Does not touch the Creation tables, Cross-Ideaverse section, or Unsorted section.
updated: 2026-05-13
---

# Navigation Builder

The user's folder structure already says how their vault is organized. Navigation-builder reads it, asks the user a few targeted questions, and turns it into the Navigation half of the Vault Map — the section that tells future-AI where everything lives.

## User Q&A

A condensed source-of-truth record of setup choices. Tight bullets, one or two lines each. Persists across runs. Edit a bullet to update on the next run.

- **Vault Map output path?** TK (default `/AIOS/Maps/Vault Map.md`)
- **Folder framework in use?** TK (e.g. ACE, Johnny Decimal, PARA, custom — auto-detected when possible)
- **How should folder descriptions be written?** TK (default: tight one-liners; alternative: warmer prose)

Per-folder situational flags (skip, read-only for AI, inbox-shaped, naming gotchas) are NOT asked upfront. AI proposes them per folder during Phase 3 — the user just reacts. The accumulated flags become the `## Conventions` sub-section in the assembled Vault Map.

## When to use

Triggered when the user wants to populate or refresh the Navigation half of their Vault Map — typically:

- After me-builder has been run and the vault has a settled folder structure
- When folders have been added, renamed, or restructured meaningfully
- When migrating into a fresh vault and starting over

If the user says any of: "build my vault map navigation," "set up vault map navigation," "map my folders," "explain my folders to AI," "refresh vault map navigation" — fire this skill.

## When NOT to use

- Folder structure is in flux. If the user is mid-reorganization, wait — annotating folders that are about to move wastes effort.
- The user wants to populate the Creation tables. That's `[[creation-builder]]`'s job.
- The user wants to describe how this vault talks to another vault. That's the Cross-Ideaverse section, edited by hand or in a separate skill.

## What gets built

The output lives in a Vault Map file at `/AIOS/Maps/`. Phase 0 creates the destination — either a fresh `Vault Map.md` (if none exists) or a dated rebuild sibling like `Vault Map (YYYY-MM-DD rebuild).md` (if one does). Existing files are never overwritten. The Navigation half then populates two sub-sections inside the destination file:

**`## Brief Overview`** — a flat list of root-level folders with one short annotation each. The fast-scan view. Future-AI reads this first to orient.

**`## Expanded Overview`** — a nested list, root + one level deep, with one-line annotations on every entry. The reference view. Future-AI reads this when it needs to know which subfolder to use.

Optionally, navigation-builder appends a small `## Conventions` sub-section capturing non-obvious habits — folders that are read-only for AI, where the inbox drains and how often, and any folder names that mean something different than they sound.

**After the user approves the draft**, if the destination was a rebuild sibling, navigation-builder offers (opt-in) to merge the Navigation section back into the original Vault Map. See Phase 5 for mechanics. The merge replaces only `# How to Navigate your Folder Structure` and leaves the rest of the original Vault Map untouched.

## What does NOT get built

- The `# How to Create Notes Properly` section — owned by `[[creation-builder]]`
- The `# How to interact with other Ideaverses` section — owned by the user
- The `# Unsorted` section — left alone
- The header / links table at the top — only updated if missing or stale; otherwise untouched

## Workflow

### Phase 0 — Welcome & destination file

**Mandatory first step.** Before scanning, before asking, before anything else: give the user a warm welcome and create the destination file. They're about to walk through a meaningful setup; the welcome reassures them what they're doing, the file gives them a real place on disk where they can watch progress accumulate.

**Welcome announcement template:**

> *"Hey there. You are about to help your AI assistant understand how to navigate your Ideaverse vault of notes.*
>
> *Most importantly, please ensure that this chat conversation has access to the main folder on your computer where your notes reside. That access is what lets navigation-builder scan your folder system on your behalf and generate questions and make suggestions based on what it actually finds."*

**Then verify access** by listing the vault root. If access fails, pause and ask the user to grant folder access before continuing.

**Then create the destination file.** Two cases:

- **No existing Vault Map at `/AIOS/Maps/Vault Map.md`** — create the file at the default path with the starter scaffold below.
- **Vault Map already exists** — create a sibling at `/AIOS/Maps/Vault Map (YYYY-MM-DD rebuild).md`. Never overwrite the existing file. The user can compare or merge after Phase 5.

**Starter scaffold for the destination file:**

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

# How to Navigate your Folder Structure

*Navigation-builder is mapping this vault now. Sections will populate as you confirm each cluster.*
````

**Then announce the destination:**

> *"I've gone ahead and created the Vault Map note at `/AIOS/Maps/[filename]`, and that's where I'll be mapping out the terrain of your knowledge system so I can effectively, efficiently, and confidently navigate your notes on your behalf."*

If a rebuild sibling was created (because Vault Map already existed), add: *"Your existing Vault Map at `/AIOS/Maps/Vault Map.md` is untouched. The new draft lives at `[rebuild filename]` so you can compare or merge later."*

Only after Phase 0 completes — welcome delivered, access verified, destination file created and announced — does Phase 1 begin.

### Phase 1 — Setup

Now that the destination file exists (Phase 0), Phase 1 is a brief orientation. AI takes a first look at the vault, names what it sees in plain language, and confirms a few baseline choices before any deeper scanning begins. Three findings, each surfaced conversationally with a one-sentence "why this matters" so the user doesn't have to translate jargon. The situational decisions (which folders to skip, which are read-only, where the inbox drains, naming gotchas) all happen later in Phase 3 — folder by folder, in context.

**Open with a brief framing:**

> *"Let me take a quick look at your vault and share what I see at a high level. A few small things to confirm before we go folder by folder."*

**Then deliver all three findings in a single message.** They're small. Only Finding 3 (Writing style) actively needs a response — Finding 1 is a "sound right?" check, Finding 2 is a re-anchor with no question. Splitting them across turns adds lag for no benefit. The user reads, reacts to what needs reacting to, and Phase 1 closes.

**1. Framework — what kind of folder system the vault uses.**

Pattern-match the vault root against known frameworks (LYT ACE, Johnny Decimal, PARA, Karpathy Wiki). Then announce it like you'd describe it to a friend:

> *"At a high level, it looks like you're using the LYT ACE folder framework — `+`, `Atlas`, `Calendar`, `Efforts`, `x`, plus `AIOS`. That gives me a starting frame for how things are organized. Sound right?"*

If no known framework matches, name the root folders directly:

> *"At a high level, these are your root folders: [list]. I don't recognize this as a named framework — what would you call your system?"*

After the user confirms or corrects, write the framework finding into the destination file under `# How to Navigate your Folder Structure`, replacing the placeholder line. One line, neutral, no per-folder annotations yet:

````markdown
*Framework: LYT ACE — `+` (inbox), `Atlas` (timeless knowledge), `Calendar` (time-based notes), `Efforts` (projects and works), `x` (xtras), plus `AIOS` (AI Operating System).*
````

The full per-folder annotations come in Phase 3.

**2. Output path — where the rebuild lives.**

Already established in Phase 0, but worth a quick re-anchor since everything else writes to it. No question — just state it:

> *"The rebuild Vault Map I'm filling in lives at `[destination path]` — your original Vault Map is untouched. Continuing there."*

**3. Writing style — how folder descriptions will read.**

The only setup choice the user actively needs to make. Frame it plainly, no jargon:

> *"When I describe each folder in the map, the default is tight one-liners — fast to scan, easy to skim. If you'd prefer warmer prose (more conversational, longer), say so. Otherwise, one-liners it is."*

Confirm-by-silence is fine here. If the user says nothing or "default," go with one-liners.

**After all three are confirmed**, briefly note that Phase 1 is done and Phase 2 (folder scan) starts next. No additional file change required at this point — the framework note is in, the destination is locked, the writing style is set.

### Phase 2 — Folder Scan

**2a. List the root.**

Run `ls` on the vault root. Skip dotfolders (`.obsidian/`, `.trash/`, `.git/`, etc.). Skip anything the user named in the "folders to skip" Q&A bullet.

**2b. Detect the framework.**

Pattern-match the root folder names against common frameworks:

- ACE: `+`, `Atlas`, `Calendar`, `Efforts`, `x` (with optional `AIOS`)
- Johnny Decimal: numbered folders (`10-19_Foo`, `20-29_Bar`)
- PARA: `Projects`, `Areas`, `Resources`, `Archive`
- Karpathy Wiki: flat folder of concept notes
- Custom: anything else

If a known framework is detected, name it in the announcement to the user. If nothing matches, ask the user what to call their structure. Don't impose a framework that isn't there.

**2c. List one level deep.**

For each kept root folder, run `ls` on its contents. Capture:

- Subfolder names
- A few sample file titles per folder (newest 3-5)
- Any sub-sub-folder names that appear but are NOT recursed into

Default depth ceiling = root + 1. Do not recurse further unless the user explicitly asks.

> [!question] Ask after the scan
> Anywhere we should go deeper than root + 1? For example, if `Efforts/Projects/` has meaningful sub-states like `Active`, `Simmering`, `Sleeping`, that level can be useful. Otherwise, root + 1 is the ceiling.

### Phase 3 — Annotate & write the draft

**Build the entire annotated tree in one pass — all root clusters, all subfolders, all best-guess flags — and write it directly into the destination file from Phase 0.** The file is the workbench. The user reviews the draft IN the file (in Obsidian or any markdown editor), edits in place, and tells AI in chat what to fix. Never do line-by-line confirmation in chat — that turns the skill into a chore.

For each folder, propose a one-line annotation drawn from:

- The folder name itself
- Sample file titles and counts inside it (peek before annotating; don't speculate from name alone)
- Conventions visible from filenames (e.g., `YYYY-MM-DD ...` files = time-stamped notes)
- The user's existing me.md or Vault Map if either references the folder. **Surface existing wording verbatim — never silently rewrite.**

For each folder, also propose a best-guess situational flag if one applies. Most folders won't have a flag. Don't over-flag.

**Best-guess flags AI should propose proactively:**

- **`read-only`** when the folder looks like a daily journal, freewrite space, or other human-only zone (`Calendar/Days/`, `Personal/`, `Journal/`, etc.)
- **`inbox`** when a folder name or contents look inbox-shaped (`+`, `Inbox/`, very high recent-add rate)
- **`skip`** when the folder looks private or out-of-scope (finance folders, sibling vaults at root, sync trash). Always flag — never silently omit
- **`gotcha`** when the folder's contents don't match its name (e.g., `x/z/` containing old Evernote files, `Things/` containing concept notes rather than literal "things")

**Write the full draft to the destination file.** Build three sections inside `# How to Navigate your Folder Structure`, replacing the Phase 1 / Phase 2 progress markers:

1. `## Brief Overview` — flat list of root folders, one-line annotation each.
2. `## Expanded Overview` — nested list, root + 1 (or deeper where Phase 2c flagged), with annotations under each root.
3. `## Conventions` — flag-driven, only if any flags surfaced.

**Then hand off to the user for in-file review:**

> *"The draft is in `[destination path]`. Open it, scan the annotations and flags, and edit anything wrong directly in the file. Tell me in chat what's off — wrong annotation, missed flag, folder I shouldn't have included, naming gotcha — and I'll fix what I drafted. Or just say 'looks good' and we close out."*

Iteration happens in chat AFTER the user has reviewed the file. Specific diffs only — no line-by-line cluster confirms.

### Phase 4 — Iterate

After the draft is in the file (Phase 3), the user reviews in-file (in Obsidian or any markdown editor) and tells AI in chat what's off. Iteration is diff-based, not line-by-line.

Common diff patterns and how AI responds:

- *"Wrong annotation for X"* → AI updates that line in the file.
- *"Missed read-only flag for Y"* → AI adds the flag inline AND updates the Conventions section.
- *"Skip folder Z"* → AI removes Z from the Expanded Overview and adds it to Conventions under "Skipped from this map."
- *"Merge `Foo/` and `Bar/` — they're duplicates"* → AI surfaces the redundancy in chat (and optionally in Conventions), but doesn't move folders. File reorganization is the user's call, not navigation-builder's.
- *"Looks good"* → AI confirms the file is final, then proceeds to Phase 5 (merge offer). If the destination was a fresh `Vault Map.md` (not a rebuild sibling), Phase 5 is skipped — there's nothing to merge into.

Never re-write the whole draft in chat. Make targeted edits to the destination file based on the user's diffs. Re-confirm only when an edit is structural enough to warrant it (e.g., "I'm removing all `x/` subfolders — confirm?").

### Phase 5 — Merge (optional)

Only runs when Phase 0 created a rebuild sibling. Strictly opt-in — never assume the user wants AI to perform the merge, and never act on silence.

**After Phase 4 closes out, offer the merge plainly:**

> *"Want me to merge the rebuild's Navigation section into your original Vault Map, or would you rather handle it yourself?"*

Wait for an explicit yes or no. If the user gives a yes, proceed. If they decline or want to do it manually, confirm the rebuild file path so they can find it later, and drop the offer — don't re-ask further down the conversation. The initial-setup callout (if present in the original) stays untouched in that case; the user can tick its navigation-builder checkbox themselves once they merge manually.

**If the user opts in:**

1. Read both files in full. The rebuild owns the Navigation half (`# How to Navigate your Folder Structure` — including Brief Overview, Expanded Overview, and Conventions sub-sections).
2. In the original, replace the entire `# How to Navigate your Folder Structure` section with the rebuild's version. Stop at the next top-level `#` heading.
3. Leave everything else in the original untouched: frontmatter, the header callout / links table, `# How to Create Notes Properly`, `# How to interact with other Ideaverses`, `# Unsorted`, and any prose between sections that doesn't belong to Navigation.
4. **Tick the navigation-builder task in the initial-setup callout** if present. Look for a callout block (typically `> [!NOTE]+ Notes for initial setup`) that contains a checkbox referencing `[[navigation-builder]]`. Change `- [ ] the [[navigation-builder]] …` to `- [x] the [[navigation-builder]] …`. Don't touch the creation-builder checkbox — that belongs to `[[creation-builder]]`. Don't delete the callout — that belongs to `[[creation-builder]]` too. If no such callout exists (older or non-starter vaults), skip silently.
5. Report back in chat with a 2–4 line summary: what was replaced, what was preserved, and whether the initial-setup checkbox was ticked.
6. Leave the rebuild sibling in place — the user manages cleanup on their own cadence. Don't offer to delete it. Move directly to Phase 6.

**Edge cases for merge:**

- **Original has no `# How to Navigate your Folder Structure` heading.** Insert the section near the top of the body (after the header table) rather than searching for a heading that isn't there. Note the insertion in the chat summary.
- **Original's Navigation section contains hand-written content not present in the rebuild** (a user-written paragraph between sub-sections, custom callouts, etc.). Surface the diff in chat BEFORE overwriting — don't silently delete user-authored prose.
- **Phase 4 hasn't actually closed out.** Don't merge a mid-iteration draft. The merge target is an approved rebuild, not a work-in-progress.
- **User wants partial merge** ("merge Brief Overview only, keep my old Expanded Overview"). Honor it — replace only the named sub-sections. Note what was kept.

### Phase 6 — Handoff to creation-builder

The Navigation half is done. Phase 6 closes the skill by offering the natural next step: building the Creation half (the `# How to Create Notes Properly` section), which is owned by `[[creation-builder]]`.

This phase runs whether or not the user opted into the Phase 5 merge — completing Navigation is the trigger, not the merge itself.

**Ask plainly:**

> *"Are you ready to create the second part of the Vault Map using the creation-builder skill?"*

If the user says yes (or "go"), fire `creation-builder` immediately. If they decline or want to come back to it later, close out cleanly — no further follow-up offers, no nudging.

Do NOT ask about the rebuild sibling, cleanup, or anything administrative. The handoff to creation-builder is the only question Phase 6 asks. Anything else the user wants to handle (deleting the sibling, tweaking preserved prose, etc.) is on them.

## Rules

- **Reaction over recall.** Never ask the user to enumerate folders by category (skip, read-only, inbox, gotcha). Surface each folder with a best-guess flag and let them react in context. Per me-builder's rule: "Don't ask hostage-taker questions."
- **Default depth = root + 1.** Deeper only on explicit user request, and only for the specific folders flagged.
- **Annotations are one line each.** Not paragraphs. If a folder needs more than one line, that's a sign the folder should be split or the annotation needs trimming.
- **Quote, don't rewrite.** If the user has existing annotations in the Vault Map, surface them verbatim — never silently rephrase. DO NOT REWRITE USER applies here too.
- **One folder cluster at a time.** Don't fire a wall-of-text dump of every folder annotation at once.
- **Folder content drives annotations.** Peek inside before annotating; don't speculate from folder name alone.
- **Skip dotfolders and user-named skips.** Always.
- **Show before saving.** The Vault Map is an existing file. Ask before editing.
- **Merge is opt-in.** Never edit the original Vault Map unless the user explicitly says yes to the Phase 5 merge offer. Silence is not consent.
- **Initial-setup callout awareness.** If the original Vault Map contains a `> [!NOTE]+ Notes for initial setup` callout (the starter-vault checklist that references both builders), navigation-builder ticks its own checkbox during a Phase 5 merge — never the creation-builder one, and never the whole callout. Deletion of the callout belongs to `[[creation-builder]]`.
- **Stay in the Navigation lane.** Never touch the Creation section, Cross-Ideaverse section, or Unsorted section — including during a Phase 5 merge. The initial-setup callout is the lone exception (and only for its own checkbox).
- **No phantom links.** Per the universal rule: only wiki-link to notes that exist.

## Edge cases

- **Brand-new vault, only a few folders.** Phase 2 returns minimally. Build a small Brief Overview, skip the Expanded Overview, and leave a placeholder: `*Expand as the vault grows. Re-run navigation-builder later.*`
- **Many root folders (10+).** Cluster more aggressively — group by purpose if the framework supports it (ACE: Atlas + Calendar + Efforts + AIOS + x as separate clusters).
- **Subfolders that warrant going deeper.** User flags specific paths in Phase 2c. Recurse only those — never blanket recurse.
- **Re-run on an existing Navigation section.** Read the existing Vault Map's Navigation section first. Surface each existing line as the proposed annotation in Phase 3 — let the user keep, edit, or replace. The new output goes to the rebuild sibling file (per Phase 0); the user merges manually after.
- **Vault root contains a sibling ideaverse.** Note it in the Conventions section, then defer detail to the Cross-Ideaverse section (out of scope here).
- **A folder's name doesn't match its contents.** Surface the mismatch and ask before annotating. The annotation should describe what's actually in the folder, not what the name implies.
- **Folder is empty.** Annotate as `(empty — placeholder)` or skip if the user prefers.

## First Run, Best Practice

Run navigation-builder after me.md exists and the vault's folder structure has settled. The output is meant to be re-runnable — folders evolve, and the Navigation section should evolve with them. Pair with creation-builder once the templates folder is in shape.
