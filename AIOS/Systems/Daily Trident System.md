---
up:
  - "[[Skill Map]]"
related:
  - "[[AI OS Autobuilder System]]"
  - "[[Daily Trident System]]"
  - "[[Sherpa System]]"
  - "[[Weekly Review System]]"
  - "[[Rock Tumbler System]]"
  - "[[Chronicler System]]"
  - "[[Janitor System]]"
  - "[[Courier System]]"
created: 2026-01-01
collections:
---
Welcome to the **🔱 Daily Trident System.** It's composed of three prongs, three daily notes:

> Your Daily Note, The Daily Brief, The Daily Log

- **The Daily Note is for you.** This is your journaling and reflection space.
- **The Daily Log is for AI**. This is where AI interstitially journals throughout the day. As work occurs throughout the day, your AI will write a brief record of what happened. 
	- This is a context log for your AI, and it gives you a way to trace things back to review AI actions when needed.
- **The Daily Brief is where you both interact.** A daily and dynamic workspace for collaborating with AI to surface what matters, get nudged and even assisted on next actions, and every interaction builds further personalization as your AI assistant understands your priorities and how you work.

![[the-daily-trident-system.jpeg]]

The Daily Brief is what’s most exciting. I start my workday by opening the day’s new Daily Brief. It gives me the weather, it reminds me of what’s important, and surfaces things I might be forgetting.

But wait, there’s more! I also respond in the Daily Brief. I tell AI to change priorities, schedule events, draft emails, etc…all from that Daily Brief note.

As that’s happening, your AI assistant is updating the Daily Log note to capture the things of significance that are happening throughout the day, so that it (and you) have a record of what happened and what decisions were made.

Combine that with your Daily Note—the lifeblood of many of our knowledge systems—and you have something new and powerful: The Daily Trident System!

---

When (and how) to use:

- Every day. The trident is the daily rhythm — without it, your AI has no situational awareness, no record of what already happened today, and you have no single place to think with it.
- Throughout the day: 
	- open the Daily Note for human reflection. AI doesn't touch.
	- read the Daily Brief to land in your day with context.
	- the Daily Log writes itself as work happens.

When **not** to use:

- As a task manager. The trident is a context system, not a tracker. Complex task management belongs in `Efforts/Tasks/` or your task tool of choice.

How to use:

The trident largely runs on autopilot via scheduled tasks (Daily Brief once each morning, Daily Log hourly during the day — see each skill's `## Schedule` section for defaults). 

Skills used:

- [[daily-brief]]: This is the main skill.
- [[daily-log]]: This is the third part of the trident. It's the one mainly for AI to write & reference.
- ---
- [[autobuilder-daily-brief]]: This is the AI OS Autobuilder program. 

The trident hand-off:

- By morning, your Daily Brief is waiting. Throughout the day, your Daily Log writes itself. Your Daily Note is open whenever you want to reflect. Across the three, you (and your AI) hold a complete picture of the day — what's planned, what happened, what mattered. The Log feeds tomorrow's Brief; tomorrow's Brief surfaces what you logged today. The loop closes itself.

---

Proper Examples:

- *"Morning: the Brief lands."* daily-brief reads calendar, inbox, active projects, weather, and yesterday's log. You wake up to a one-page situational read on the day, ready to annotate with `NM:` bullets and `{action markers}` as it unfolds.
- *"Mid-afternoon: 'log this — just sent the preview.'"* daily-log captures it under a timestamped heading so future-you (and future-AI) have the record. Tomorrow's Brief reads it back to you.
- *"After dinner: freewrite or talk in today's Daily Note in `Calendar/Days/`."* This is human prong. AI doesn't touch it. That's the point.

Improper Examples:

- *Treating the Daily Brief like a to-do list.* It's a working document, not a comprehensive tracker. 
- *Letting AI write in the Daily Note.* The human prong is human. If AI starts journaling for you, you've lost the point of the trident.
- *Reading yesterday's Brief and treating it as today's.* Briefs are daily by design. Stale briefs lose their force.

---

Here's a nice table to understand each prong of the Daily Trident System:

| Prong       | Who writes              | Where it lives                                      | When it's touched                            | Purpose                                         |
| ----------- | ----------------------- | --------------------------------------------------- | -------------------------------------------- | ----------------------------------------------- |
| Daily Note  | You (human only)        | `Calendar/Days/` or where you keep your daily notes | Whenever you reflect                         | Journaling, freewriting, end-of-day landing     |
| Daily Brief | AI drafts, you annotate | `AIOS/History/`                                     | Morning (5:55 AM default), then over the day | Shared workspace — context in, instructions out |
| Daily Log   | AI only                 | `AIOS/History/`                                     | Hourly during work + on demand               | Record of what AI did and what changed          |

---

