---
up:
  - "[[Skill Map]]"
related:
  - "[[weekly-review]]"
  - "[[daily-brief]]"
created: 2026-06-28
collections:
  - "[[Skills]]"
rank: 4.0
status: Active
system: "[[Weekly Review System]]"
triggers:
  - meal planning
  - plan meals
  - plan my meals
  - fill out the meal plan
  - what are we eating this week
  - meal plan for the week
  - run meal planner
name: meal-planner
description: "Walks Alex through the week's meals via brain dump, then formats the output into the Weekly Meal Plan note. Can run standalone or as part of the weekly review. If called from weekly review, week context (WFH days, events) is already known — use it."
updated: 2026-06-28
---

# Meal Planner

Lightweight brain dump → formatted note. Alex talks through the week's meals; Claude formats it into `Calendar/Weekly-Notes/Week of YYYY-MM-DD Meal Plan.md`.

## Context

If invoked from within the weekly review, week context (WFH/office days, events, social plans) is already known from Q3. Use it — don't re-ask for what you already have.

If invoked standalone, check if a Weekly Note already exists for this week (`Calendar/Weekly-Notes/`). If it does, read it for schedule context before asking. If it doesn't, ask one question upfront: "Anything I should know about the week — WFH days, events, anything that affects when you'll cook?"

## The Process

### 1. Prompt the brain dump

Ask: "What does the week look like for food?"

Accept a free-form response. Alex may mention meals by day, ingredients she needs, prep she wants to do ahead, events that affect cooking (hosting, dining out, travel). Don't interrupt — let it land, then organize it.

### 2. Parse and clarify

From the brain dump, extract for each day:
- **Meal** — what's being made (or "out", "leftovers", "TBD", "road food", etc.)
- **Shop** — anything that needs to be bought before that meal
- **Prep-ahead** — any components that can be done in advance

If a day is genuinely unclear, ask. Don't fill gaps with guesses.

### 3. Show the formatted plan

Present the full week's plan in the meal plan note format before writing. Give Alex a chance to correct anything.

### 4. Write the note

Write `Calendar/Weekly-Notes/Week of YYYY-MM-DD Meal Plan.md` using `Template - Weekly Meal Plan.md`.

If a meal plan note already exists for this week, ask before overwriting.

### 5. Confirm

One line: what was written and where.

## Rules

- **Don't fabricate meals.** If a day wasn't mentioned and isn't inferable from context, leave it blank — don't fill it with a plausible suggestion.
- **Keep the shop list grounded.** Only include items Alex explicitly mentioned needing to buy.
- **TBD is a valid meal.** Don't push for resolution on uncertain days.
- **Don't re-ask for context you already have.** If week context came from the weekly review, use it.

## Edge Cases

- **No template found:** Stop and tell Alex. Don't create the note without it.
- **Meal plan note already exists:** Ask before overwriting. Alex may want to update rather than replace.
- **Called mid-week:** Fine. Write what's known for the remaining days; leave past days blank or note them as elapsed.
