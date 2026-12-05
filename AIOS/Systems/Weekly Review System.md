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
Welcome to the **♻️ Weekly Review System.**

The Daily Trident gives you a record of each day. The Weekly Review gives you a *read* on the week: patterns, through lines, what happened, what didn't, what to carry forward.

Most weekly reviews fail for the same reason: by Sunday, you've forgotten what happened on Tuesday. The Weekly Review System solves this by reading the artifacts you already created: your daily notes, daily briefs, and daily logs, as well as your most recent weekly review, and surfacing a summary you can react to.

You're still noting the things that are top of mind yourself, but you can also trust that the system will pick up a few things you might have missed. Meaning you don't have to scour each daily note for every detail.

As noted above, the key part is that *you* are still the one who does your weekly review. You sit down, reflect, and write your own review-preview note first. 

The AI-generated version comes second — as an additional lens, not a replacement. The reason this works is because you've already formed your own take. When you then read the AI version, you're comparing perspectives, not outsourcing the thinking.

The AI synthesizes what happened across your daily notes, compares it against last week's stated priorities, and flags patterns you might not see when you're inside the week living it.

With the note that AI generates, it's not a replacement for your weekly note; it's a supplementary one that acts as a safety net for a few more details and a lens to look at your previous week from a new perspective.

By doing so, it keeps you in the driver's seat while also allowing you to more mindfully plan ahead with this additional context.

---

When (and how) to use:

- End of the week — Friday afternoon or Sunday evening, when you want to land the week before the next one starts.
- When you've had a stretch of busy days and have lost track of what actually moved.
- Before a Monday-morning planning session, so you walk in with a clean read of the prior week.

When **not** to use:

- Mid-week. The Weekly Review is a reflection skill, not a steering skill. Use the Daily Brief mid-week.
- When you haven't been using the Daily Trident. Without daily notes, briefs, and logs to read back, the review has nothing to discern from. Run the trident first; the review compounds on it.
	- The only exception to this would be if you prefer to work out of a weekly note all week (rather than individual daily notes). If your weekly notes are robust enough, this review may still have enough context.
- You don't have time to do your own weekly review at all. This system supports the user-driven process–it shouldn't replace it.
- You don't have time to discern what the AI surfaces. Some of what shows up in the AI-generated note may be missing context that wasn't captured in recent daily or weekly notes. You know best.

How to use. Invoke by saying:

- "run the weekly review system"
- "run weekly review"
- "review my week"
- "help me review my week"
- "preview my week"

Skills used:

- [[weekly-review]] — reads the past week's daily notes, briefs, and logs, as well as the most recent weekly review, then drafts a weekly review note for you to react to.

Templates used:

- [[Daily Template]] — The lean daily note template we include as part of the daily trident.
- [[Weekly Review-Preview Template]] — the human-facing template for the weekly review note itself. Where the review lands and where you react.
- [[Weekly Review-Preview AI Template]] — the AI-facing variant with the same structure, used by `weekly-review` when drafting the note for you.

The Weekly Review hand-off:

- The output is a single note covering the week. You react to it — keep what resonates, cross out what doesn't, add what got missed.
- The review feeds the next week's Daily Brief, which surfaces what you carried forward. The Trident and the Review form a closed loop: days roll into a week, the week sets up the next.

---

Proper Examples:

- *"Run my weekly review."* The skill reads Monday → Friday's daily notes, briefs, and logs, then drafts a one-page summary — what got done, what stalled, what surprised you. You react in your own voice.
- *"Quick weekly review before Monday."* You scan the draft Sunday evening, mark two items to bring forward, and your Monday brief picks them up the next morning.
- **Source material.** The user has five daily notes from the past week and a weekly review-preview note from last Sunday. Daily notes include task lists, a few meeting references, and some energy/mood language ("scattered today," "finally in flow on the outline").
- **Output.** An AI-generated `AI Weekly Review-Preview — 2026-W20.md` that synthesizes wins (shipped the newsletter, closed two open loops), flags recurring themes (the course idea appeared four days running), names drift (the book outline — last week's top priority — got one day of attention), and suggests two carry-forward priorities with short rationale.
	- **Pattern layer.** The AI notes that "scattered" appeared on the same days as back-to-back meetings — a correlation the user hadn't noticed. It closes with a question: "The course idea keeps showing up but isn't on your priority list — is that intentional or is it asking for a slot?"

Improper Examples:

- *Skipping the trident all week, then expecting a meaningful review.* The review reads what's there. Empty days produce empty reviews.
- *Treating the review as a planning document.* It's a discerning pass on the past week, not a sprint plan for the next. Planning belongs in your Efforts/Projects work.
- *"Run weekly review"* — but the user hasn't written any daily notes this week. There's nothing to synthesize. The skill tells the user there's not enough source material and offers to run when notes are available. It doesn't generate a review from nothing.
- *"Review my week"* — but the user hasn't done their own review-preview yet. The skill gently reminds them that the intended flow is user-first, AI-second. It can still generate if the user prefers, but notes the recommendation.