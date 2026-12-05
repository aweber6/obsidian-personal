---
up:
  - "[[Skill Map]]"
related:
  - "[[Weekly Review System]]"
created: 2026-01-01
collections:
  - "[[Skills]]"
rank: 4.6
status: Active
system: "[[Weekly Review System]]"
triggers:
  - run the weekly review system
  - run weekly review
  - review my week
  - help me review my week
  - preview my week
dependencies:
  - "[[Template - Weekly Note]]"
name: weekly-review
description: "Weekly intake session. Triages the project list, captures any new projects, collects next-week context, then writes the Weekly Note for the coming week. Three questions, one at a time. Claude proposes all vault changes before acting."
updated: 2026-06-28
---

# Weekly Review

An intake session, not a synthesis. The goal is to leave with the project list accurate, the vault up to date, and a Weekly Note written for the coming week that the daily brief can read all week.

## User Q&A

A record of your answers to the first-run questions. Once configured, these persist across runs.

- **Where do your daily notes live?** `Calendar/Daily-Notes/`
- **Where do your weekly notes live?** `Calendar/Weekly-Notes/`

## When to Use

- You want to triage your project list and make sure statuses are accurate.
- You want to capture anything new before the week starts.
- You want the daily brief to have context about the coming week.

## When NOT to Use

- You don't have 15–20 minutes to work through it. A partial intake is worse than none — statuses will drift and the Weekly Note will be incomplete.

## Invocation

The user says any of:
- "run the weekly review system"
- "run weekly review"
- "review my week"
- "help me review my week"
- "preview my week"

# The Process

## 1. Orient

Tell Alex to pull up her project list (`Execution/Projects/`) to scan before we begin. Once she's ready, go straight to Q1. Do not read through every project yourself.

## 2. Intake — Three Questions

Surface one question at a time. Wait for a response before moving to the next.

**Q1 — Status changes & closures**
"Any projects changing status or closing out?"

Accept a brain dump. From the response, identify: which projects are changing status, which are closing out, and what the new status should be for each. Hold these — don't act yet.

**Q2 — New projects**
"Anything new that needs to be created or captured?"

Accept a brain dump. Identify what needs to be created — new projects, new support notes, anything else. Note the type and enough detail to create it properly. Hold these — don't act yet.

**Q3 — Next week context**
"What does next week look like?"

Prompt for: WFH vs. office days, events, social plans, anything time-sensitive or on the radar. Accept a brain dump. Format this into the Schedule and Events & Plans sections of the Weekly Note. Hold — don't write yet.

## 3. Propose Changes

Surface everything from Q1–Q3 together before touching anything:

- **Status changes:** list each as `[[Project Name]]` → new status
- **New items to create:** list each with type and working title
- **Weekly Note preview:** show the Schedule and Events & Plans content you'll write

Wait for approval before proceeding.

## 4. Execute

After approval:

- Update `status` frontmatter in each relevant project note
- Create new project notes using `Template - Project Note.md` — read the template before creating
- Do not modify daily notes or any file outside `Execution/Projects/` and `Calendar/Weekly-Notes/`

## 5. Weekly Commitments

For each active project (reflecting the post-triage list), ask:
"What specific progress do you want to make on [[Project Name]] this week?"

One question per project, one line of response expected. Write each answer into `## Weekly Commitments` in the Weekly Note as:

```
- **[[Project Name]]:** [one-line commitment]
```

## 6. Write the Weekly Note

Create `Calendar/Weekly-Notes/Week of YYYY-MM-DD.md` using `Template - Weekly Note.md`. Fill in:

- `## Schedule` — WFH/office/off days from Q3
- `## Events & Plans` — events and context from Q3
- `## Weekly Commitments` — one line per active project from Step 5
- Leave `## Review Notes` blank for Alex to fill optionally

If a Weekly Note already exists for this week, ask before overwriting.

## 7. Offer Meal Planning

Ask: "Want to do meal planning now?"

- **Yes** → run the [[meal-planner]] skill. Week context from Q3 is already known — pass it through so Alex doesn't have to repeat herself.
- **No** → skip. The Meal Plan note stays blank for now and can be filled out independently later.

## 8. Hand Off

Confirm what was done in two to three lines: statuses changed, notes created, Weekly Note written, meal plan filled out (or skipped). Link to the Weekly Note.

# Rules

- **Propose before acting.** Never update a project status or create a note without showing the full list of proposed changes and getting approval first.
- **No hallucinated projects or events.** If it wasn't said in the intake, it doesn't go in. Don't infer new projects from daily notes without explicit confirmation.
- **Stay concrete.** Use actual project names and wiki-links. "A project" is useless. `[[E&P Wedding Outfit]]` is useful.
- **Don't over-interpret.** If Alex says a project is closing, close it. Don't offer opinions on whether that's the right call.
- **Don't duplicate vault rules.** Conventions for note creation live in the Vault Map. Follow them; don't restate them here.
- **Read the template before creating any note.** Templates change. Always read `Template - Project Note.md` fresh before instantiating it.

# Edge Cases

- **No Weekly Note template found:** Stop and tell Alex. Don't create a note without the template.
- **Project note not found during status update:** Flag it rather than skipping silently. The project list may be out of sync.
- **First run ever:** No prior Weekly Note exists to compare against. Proceed with intake as normal; note in the hand-off that there's no prior baseline.
- **Alex wants to skip a question:** Fine. Note what was skipped in the hand-off so it's clear the Weekly Note may be incomplete.

---

Back to [[Weekly Review System]]
