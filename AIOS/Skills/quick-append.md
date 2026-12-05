---
up:
  - "[[Skill Map]]"
related:
  - "[[verbatim]]"
  - "[[summarizer]]"
created: 2026-05-08
collections:
  - "[[Skills]]"
rank: 3
status: Active
system:
  - "[[Chronicler System]]"
triggers:
  - quick append
  - quick-append
  - append this
  - append this to my daily note
  - add this to my daily note
  - drop this in my daily note
  - capture this to my daily note
  - jot this down
  - add to today
  - quick add
dependencies: []
name: quick-append
description: |
  Quickly append a chunk of an AI conversation (or any text the user passes) to a note. Defaults to today's daily note in `Calendar/Days/`. Frictionless — no reading, no analyzing, no rewriting. Just appends the chunk with a small timestamp marker so the user can capture a thought mid-flow without leaving Cowork. Use whenever the user wants to drop something into their daily note (or another note) without breaking out of their current task.
updated: 2026-05-08
---

# Quick Append

Capture a thought into a note without breaking flow. Defaults to today's daily note. Just appends — never reads or rewrites the content.

> [!question] Ask on first run
> By default, quick-append saves to today's daily note. For that to work, please specify the file path where AI can find your daily note (e.g., `Calendar/Days/YYYY-MM-DD.md`). Once set, AI will resolve "today" to the matching dated file each time you invoke this skill. If your vault doesn't have a daily note for today yet, AI will create one in that folder using the same naming pattern.

## When to use

- Mid-task in Cowork, a thought surfaces that belongs in the daily note. Capture without context-switching.
- An AI conversation produced a chunk worth keeping (a phrase, a list, a snippet). Drop it in.
- The user wants something archived to a specific note without summary or analysis.

## When NOT to use

- The user wants the conversation captured word-for-word with full context — use [[verbatim]] instead.
- The user wants a structured summary with takeaways — use [[summarizer]] instead.
- The chunk needs to be reformatted, polished, or analyzed before going in — use a different skill.

## Workflow

### 1. Resolve the target

- **Default:** today's daily note at the configured path (e.g., `Calendar/Days/YYYY-MM-DD.md`).
- **Override:** if the user names a different note ("append this to my Guitar MOC"), use that instead.

If the daily note for today doesn't exist yet, create it using the standard naming pattern and continue.

### 2. Resolve the content

Take what the user passed — the chunk of conversation, the typed thought, the snippet they pointed at. **Do not read it for meaning. Do not summarize. Do not paraphrase.** The whole point is frictionless capture.

### 3. Append

Append to the bottom of the target note. Add a small timestamp marker so the entry is locatable later:

```markdown
### HH:MM AM/PM ET

[the chunk, exactly as passed]
```

Use the user's local time zone if known; ET as default fallback.

If the target note already has timestamped entries and an open most-recent block, the user may prefer the chunk added under that block rather than under a new timestamp. When in doubt, default to a new timestamp — fresh entries are easier to scan than mixed-time blocks.

### 4. Confirm

Report in chat: file path appended to, timestamp used, character count or first few words of the appended chunk for verification. One line is enough.

## Output

- The target note with the chunk appended at the bottom under a timestamp header
- A one-line confirmation in chat

## Rules

- **No reading for meaning.** This skill is a courier, not an editor. Pass the content through untouched.
- **No summarizing or paraphrasing.** Even if the chunk seems messy.
- **No reformatting** beyond adding the timestamp wrapper.
- **Default to today's daily note.** If the daily note path isn't configured, ask once (the first-run callout). Don't ask again.
- **Always append; never overwrite.** Every invocation adds, never replaces.
- **One-line confirmation only.** The point is speed. Don't elaborate.

## Edge cases

- **Daily note doesn't exist yet for today.** Create it in the configured folder using the YYYY-MM-DD pattern. Don't add a template; the daily note's own templates handle that on first edit.
- **User passes no content.** Ask what to append; don't infer from the conversation.
- **Target note is open in Obsidian.** Appending still works — Obsidian picks up the change. No need to ask the user to close it.
- **User wants the chunk added under an existing header rather than at the bottom.** Honor it if specified ("append this under my Notes header in Guitar MOC"). Default behavior is bottom-of-file.

---

Back to [[Chronicler System]] | [[Skill Map]]
