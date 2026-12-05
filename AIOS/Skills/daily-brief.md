---
up:
  - "[[Skill Map]]"
related:
  - "[[daily-log]]"
created: 2026-04-18
collections:
  - "[[Skills]]"
rank: 4.1
status: Active
system:
  - "[[Daily Trident System]]"
triggers:
  - daily brief
  - run my daily brief
  - build my daily brief
  - generate today's brief
  - holistic briefing
  - give me a briefing
  - what's going on
  - strategic briefing
  - catch me up
dependencies:
  - Google Calendar MCP
  - Gmail MCP
  - Weather API
name: daily-brief
description: "Daily working document. Markdown file in AIOS/History/. Pulls calendar, Gmail, weather, active projects. The user annotates with User: bullets and {action markers}. Rolling 7-day context window. Scheduled 5:55 AM {Timezone}."
updated: 2026-05-10
---

# Daily Brief

Working document. Built before you wake. Annotated at your desk.

*Connected apps: Gmail MCP, Google Calendar MCP. Things 3 pending future connector.*

## User Q&A

A record of your answers to the first-run questions. Once configured, these persist across runs.

- **Which apps have you connected to your AI?** Gmail, Google Calendar, iMessage. Things 3 (future — no connector yet).
- **Run every day, or skip some days?** Every day.
- **Personal task manager or team project app to brief on?** None for now (Things 3 is future iteration).
- **How do you mark project priority — `rank` YAML field, or another way?** No rank field currently. Sort active projects by most recently modified.
- **Most important effort that gets its own section?** None — skip this section for now.
- **Where does your intellectual life live in the vault?** No dedicated folders yet. Draw from daily notes and active projects.
- **Annotation prefix — `User:`, your first name, or initials?** `AW:`

## Principles

The structure below exists to honor these. Don't optimize them away.

- **The user's most important effort always gets its own section.** It's not just another project.
- **Don't flatten intellectual life into tasks.** Reading, thinking, and connecting ideas deserve their own space. PKM isn't productivity, it's meaning-making.
- **This is a briefing, not a review.** Briefing = here's where you are and what matters next. Review = looking backward. Different jobs.

## Output

- Save to `AIOS/History/YYYY-MM-DD Daily Brief.md`.
- If one exists for today, ask before overwriting. 
- Preserve any resolved user annotations in `# Prior Remarks` at bottom.
- **Update `Home.md`:** After saving, find the line `> [!note]- **[[...Daily Brief]]**` and replace the wiki-link with today's: `> [!note]- **[[YYYY-MM-DD Daily Brief]]**`.
- **Run every day.**

## Inputs

Equal weight. Read all before generating.

- Daily notes: `{daily notes folder}` (read only, never write)
- Prior briefs: `AIOS/History/` (last 7 days)
- Prior daily notes (last 7 days)
- Recently modified notes (last 4 days, refer to file system's modified date)
- Active projects: `{active projects folder}` — or `PROJECTS.base` if available (top 7 by `rank` YAML, full read; rest summarized)

- Google Calendar: today + tomorrow
- Gmail: unread + priority threads
- Task & Project Management Apps: None connected. Things 3 is the app (future iteration).

## Structure

Follow this order exactly.

### Front Matter

```markdown
---
up:
  - "[[YYYY-MM-DD]]"
related:
  - "[[YYYY-MM-DD Daily Log]]"
created: YYYY-MM-DD
---
```

### Header

Spacing rules:
- NO blank line between the closing `---` of the frontmatter and the `Today is...` line.
- ONE blank line between the opening bullets

```
---
... frontmatter ...
---
Today is **[Day] [Month] [Date], [Year].**

```

### Opening Bullets
Second-person voice. Bullet list. Stitch yesterday into today. What happened, what's ahead, what the day feels like. Four to six bullets, one sentence each. Follow the writing style guide (max two em dashes per paragraph).

### Active Projects by Rank (H1 in output)
Top 7 from `Execution/Projects/` with `status: active`, sorted by most recently modified (no rank field). Each project uses this format:

```
- **[[Project Name]]:** Active | Last touched [date]
	- ***State of things:*** [2-3 sentences. Current status, momentum, friction.]
	- ***Last action:*** [One line. Date + what.]
	- ***Next step:*** [One line. Specific, actionable.]
	- ***AW:*** 
```

Note: trailing space after `***AW:***` is required (cursor lands ready to type). Project name must be a `[[wiki-link]]` so it's clickable in Obsidian.

After the seven, add `+N more active projects`.

Then add:

```
### Potential projects worth considering:
```
Two to three suggestions. Mix of professional and personal. Based on activity patterns, open loops, seasonal timing. Wiki-link any project name that exists as a note in the vault.

### "Most Important Effort" (H1 in output)
*Skipped for now — no single effort designated. Revisit when one earns the spot.*

### Intellectual Life (H1 in output)
Non-project thinking work. Not tasks.
- Books in progress or recently finished.
- Essays, articles, ideas encountered.
- Research notes created.
- Connections between reading and current projects.
- Dossier or self-knowledge work.

Sources: `Calendar/Daily-Notes/`, `Execution/Projects/`, prior brief annotations. No dedicated intellectual life folders yet.

If nothing surfaces, say so in one line. Don't fabricate.

### What You Might Be Forgetting (H1 in output)
Most valuable section. Be honest, not nagging. Frame as "worth asking yourself."
- Active projects with no activity in 3+ days (not explicitly paused).
- Commitments mentioned in prior briefs or daily notes, not yet acted on.
- Time-sensitive items that could sneak up (deadlines, launches, renewals, moves).
- Opportunities mentioned but not pursued.
- Personal life items that got crowded out by work.

If nothing is slipping, say so.

### What's Next (H1 in output)
Two to four concrete actions for tomorrow or the near term. Prioritize:
1. The "most important effort" (always first).
2. Time-sensitive items.
3. High-rank projects with momentum.
4. One thing from "What You Might Be Forgetting."

Wiki-link any project name that exists as a note in the vault.

### Meal & Prep (H1 in output)
Read the current week's meal plan note (`Calendar/Weekly-Notes/Week of YYYY-MM-DD Meal Plan.md`) and weekly note (`Calendar/Weekly-Notes/Week of YYYY-MM-DD.md`) to find the week-start Monday date. Cross-reference with Google Calendar for today's schedule.

Surface:
- **Tonight:** what's planned for today, if anything. If nothing planned, say so in one line.
- **Shop:** anything that needs to be purchased today or before the next planned meal.
- **Prep:** one concrete suggestion for what to prep today, factoring in schedule — WFH days have more time, office days less. If an upcoming meal has prep-ahead components and today is a good day to tackle them, call that out specifically.

If no meal plan note exists for the current week, say so in one line and skip the section.

### Inbox Status (H1 in output)
```
- **Gmail**:
	- [Top 3-5 waiting threads with context]
- **Team Communications App (if applicable)(example: ClickUp):
	- [Recent messages, action items, open questions]
```

Include Gmail thread links where possible.

### Footer
```
*Generated YYYY-MM-DD.*
```

## Annotations

### As nested bullets
The user adds remarks as nested bullets, prefixed `AW:`.

AI adds replies to remarks as same line bullets (or nested if needed for complexity), prefixed `AI:` or `AI Update:`.


```
- ***State of things:*** The launch sprint is wrapping.
	- AW: Actually shipped yesterday. {change project rank to 4.0} 
    - AI: Project rank changed to 4.0
```


### As action markers

- User also can give AI action notes in Curly braces. 
- First word = verb. 
- The rest = instructions, free-form.

```
{draft email to Kim, mention cats, suggest 4pm}
{update project status to Active}
{add gmail link}
```

Standard verbs: draft, reply, schedule, research, move, archive, remind, update, ask, log. But any verb works.

### Execution Policy

- Internal actions (files, notes, research): execute boldly.
- External actions (email, publish, send): draft and show, never send.
- Ambiguous: ask.

## Edge Cases

- No daily note today: proceed without it.
- First run ever: skip "yesterday" references, note "First brief of the era."
- Weekend/travel: same template.
- Weather unavailable: omit, keep header clean.
- Calendar outage: note "Calendar unavailable."
- More than 7 active projects: show top 7, note remainder.

## Voice

- Second-person for the opening paragraph. 
- Neutral terse for project statuses and inbox. 
- Follow the writing style guide.

---

## First Run, Best Practice
- **Run it now**. Have user click on the Scheduled section in the Claude sidebar, and then click **"Run now"** on the new daily-log task (and any other newly scheduled task). This lets you pre-approve the tools they need (file access, connectors, etc.) so future runs don't pause waiting on permission prompts. 