---
up:
  - "[[Skill Map]]"
related:
created: 2026-07-27
collections:
  - "[[Skills]]"
rank:
status: Active
system:
triggers:
  - create a new project
  - I want to create a new project
  - I have some ideas I want to put into the system
  - I have a bunch of tasks I want to input into the system
  - help me file this into the system
  - process this brain dump
dependencies:
  - Things MCP
name: project-intake
description: |
  Takes a single idea, task, or project thought (already scoped to one topic, not a mixed multi-topic brain dump) and files it properly into the system. Decides whether it needs a new or existing project note versus just a standalone Things to-do, fills in project background (asking follow-up questions if the input is thin), splits remaining work into backlog (goes in the project's Quick Start section) versus next actions (ready to do right now, capped at 1-3 per project, spread across different GTD contexts). Pushes next actions directly into Things via MCP with a title, a proposed GTD context (Anywhere, Home, Computer, Claude, Errands, Correspondence, or Lou), and a when (Anytime, Today, or a specific date), personal side only. Always shows the full plan and gets confirmation before creating, editing, or pushing anything. Does not prioritize across projects, that's weekly-review's job. Use when Alex has one idea or task list she wants correctly placed into the vault and Things.
updated: 2026-07-27
---

# Project Intake

Turns a single idea into whatever the system actually needs — nothing, a Things task, or a full project note — and always checks with you before writing anything.

*System TBD. Filed under EXTRA for now — see the Personal System Wishlist for naming candidates considered.*

*Pushes directly to Things via MCP — personal side only, into the "💃🏽 Next Actions" area and its 7 contexts. Nothing gets written to the vault or pushed to Things until you confirm the plan.*

## User Q&A

A record of your answers to the first-run questions. Once configured, these persist across runs.

- **When does an idea skip the project note entirely?** Single step, no sub-tasks — straight to a Things line, no note. Multiple steps — propose a project.
- **How do you confirm before anything gets created?** Always. After sorting, show the plan (what note gets made/updated, what goes to backlog, what goes to Things) and wait for approval before writing.
- **How do you match an idea to an existing project?** If you name the project explicitly, that trumps everything. Otherwise scan `Execution/Projects/`, active-status notes first but check all of them, and propose the best match. Confirm before acting either way.
- **What makes something a next action versus backlog?** Two tests. (1) Is it actually doable right now, or is it waiting on a prior step, a person, or something external? Waiting = backlog. (2) Even among doable-now tasks, cap at 1-3 per project — don't flood Things with near-duplicates. When more than 3 qualify, favor a spread across different effort types (quick win vs. deep-focus vs. errand, etc.) so there's something for whatever energy you've got. This is a soft judgment call, not a formal tag system. In practice, this overlaps with GTD context (below) — variety in context is a reasonable proxy for variety in effort type.
- **What if the brain dump is thin on background?** Ask follow-up questions. You can end that with "that's all I've got" or similar — at that point, work with what you have and leave gaps blank rather than guessing.
- **How does the skill decide which Things context a next action goes in?** AI proposes a best guess, one of Anywhere, Home, Computer, Claude, Errands, Correspondence, or Lou, based on the task's nature, and shows it in the confirmation step. You can override any of them before anything gets pushed.
- **How does the skill decide "when"?** Defaults to Anytime. Uses Today or a specific date only if the input clearly calls for it. Asks if genuinely unclear.

## When to use

Fires on a single idea, task, or project thought you want correctly placed — not a mixed dump covering several unrelated things at once (that's a future splitter skill's job, which will call this skill once per idea it finds).

## Workflow

### 1. Read the input

Take the idea as given. If it's clearly several unrelated ideas tangled together, flag that and ask whether to handle them one at a time now or wait for the splitter skill — don't silently split.

### 2. Decide if it needs a project note

- Single step, no sub-tasks → skip straight to step 5 (no note, just a Things line).
- Multiple steps or ongoing work → continue to step 3.

If it's ambiguous, say so and ask rather than guessing.

### 3. Match to a project

- If you named a project explicitly, use it. Skip matching.
- Otherwise scan `Execution/Projects/` — active-status notes first, then the rest — and propose the closest match based on title and context overlap.
- No match found → propose a new project.
- More than one plausible match → show the candidates, ask which one (or "new").

### 4. Fill in background (new or existing project)

Read what's in the input for the `## Context` section. If it's thin, ask targeted follow-up questions. Stop asking once you hear "that's all I've got" (or equivalent) — write what you have and leave gaps blank. Never fabricate.

**New project note:** Before creating anything, propose 2-3 nickname + title pairs matching the vault's existing convention (scan `Execution/Projects/` for tone if unsure) — nickname short and lowercase (`budget refresh`, `new macbook`, `E&P wedding outfit`), full title starting with a lowercase action verb (`refresh ynab budget 2026`, `purchase a new macbook`, `pick out outfit for E&P wedding`). Wait for the user to pick one or adjust before writing anything.

Once a name's picked, read `x/Templates/Template - Project Note.md` first — don't reconstruct frontmatter from memory. Since this skill writes the file directly rather than through Obsidian's Templater command, `tp.file.move()` won't fire — replicate its logic by hand:

- Extract the nickname from the leading parenthetical in the title, `(nickname) Full Project Title`.
- Build `folder-name` as `{nickname with spaces replaced by underscores}-{YYMM}` (YYMM from today's date).
- Set `type: project`, `status: active`, `start-date` (today), leave `area`, `effort`, `end-date` blank unless the input clearly specifies one — don't guess.
- Write the file directly to `Execution/Projects/(nickname) Full Project Title.md` — no manual move needed since Templater never ran.

**Existing project note:** this should be rare — an existing project usually just needs more backlog items or next actions, not new background. Only touch `## Context` if the input clearly adds genuinely new background, and append rather than overwrite. If the input reads like a different scope than what's already in the note (not just an incremental addition), don't silently append and don't silently propose a new project — flag it and let the user decide which it is.

### 5. Sort the remaining work

For each task in the input:

- **Not doable right now** (waiting on a prior step, a person, or something external) → backlog.
- **Doable right now** → candidate next action.

If more than 1-3 candidates qualify as next actions for one project, trim to 1-3 — favor variety (in effort type and in GTD context, see below) over near-duplicates. The rest move to backlog even though they're technically doable now.

No project note (single-step case from step 2) → the one task is the next action. No backlog, no project.

For every next action (project-linked or standalone), propose:

- **Title** — `(nickname) task description`, or just the description if there's no project.
- **Context** — best guess among Anywhere, Home, Computer, Claude, Errands, Correspondence, or Lou, based on what the task actually requires (thinking/anywhere-doable → Anywhere; physically-at-home → Home; needs the personal computer but not AI-specific → Computer; AI/Claude work → Claude; requires leaving the house → Errands; a call, text, or message → Correspondence; something to raise with Lou → Lou).
- **When** — Anytime by default; Today or a specific date if the input clearly calls for it.

### 6. Show the plan, get confirmation

Before writing or pushing anything, show:

- What project note gets created or updated (and a preview of the background fill)
- What goes to backlog
- What goes to Things — each next action's title, proposed context, and when

Wait for approval. Adjust on request — including overriding any proposed context or when.

### 7. Write

- Backlog items → append to the project note's `## Quick Start` section as `- [ ] task description`.
- Next actions → push to Things via MCP (`add_todo`), one call per task: `title` as above, `list_title` set to the confirmed context, `when` set to the confirmed value.

## Output

- Project note written or updated in `Execution/Projects/` (if applicable).
- Next actions pushed live into Things, personal side, under the confirmed context.

## Rules

- **Never write or push without showing the plan first.** No exceptions.
- **Never fabricate background.** Ask; if the user's done answering, leave gaps blank.
- **Cap next actions at 1-3 per project.** Everything else is backlog, even if technically unblocked.
- **An explicit project name from the user always overrides matching logic.**
- **Match the existing Things title convention exactly** — `(nickname) description of task`.
- **Only ever push into the personal-side "💃🏽 Next Actions" area** (Anywhere, Home, Computer, Claude, Errands, Correspondence, Lou). Never the work-side "👩🏽‍💻" area.
- **Match Things context titles exactly as they already exist** — check `get_projects` if unsure rather than assuming or creating a new one.
- **This skill doesn't prioritize.** Sorting into buckets only. Prioritization is `weekly-review`'s job.
- **Read the template before creating a note.** Never reconstruct frontmatter from memory.

## Edge cases

- **No active projects exist yet** (first run) — skip matching, treat everything as new.
- **Idea doesn't clearly need a new project and doesn't clearly match an existing one** — surface the ambiguity, ask, don't guess.
- **Referenced project name doesn't exist under that exact title** — confirm before creating rather than assuming a typo or a new project.
- **No GTD context clearly fits a task** — ask rather than defaulting to Anywhere.
- **Things MCP unavailable or erroring** — fall back to plain-text output (title, context, when) so nothing gets lost; note that it needs to be entered manually.
