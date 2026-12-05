---
up:
  - "[[Skill Map]]"
related:
  - "[[verbatim]]"
created: 2026-05-07 16:35
collections:
  - "[[Skills]]"
rank: 4.2
status: Active
system:
  - "[[Chronicler System]]"
triggers:
  - summarize this
  - summarize the conversation
  - run the summarizer
  - apply the summarizer
  - summarize this meeting
  - summarize this transcript
  - summarizer
  - summary with takeaways
  - BLUF this
  - give me a BLUF
dependencies:
  - "[[verbatim]]"
name: summarizer
description: Summarize a conversation, meeting note, or transcript into a fixed four-part structure — BLUF, Key Takeaways & Headlines, Topics & Things, Next Steps — with the verbatim transcript preserved underneath. Use when User says "summarize this," "apply the summarizer," "summarize this meeting," or asks for a BLUF-style readout. Pairs with the verbatim skill — summarizer adds structured synthesis on top of an unedited transcript, never in place of it.
updated: 2026-05-10
---

# Summarizer

A pair-skill to [[verbatim]]. Where verbatim preserves the raw exchange word-for-word, summarizer layers a fixed structured readout on top — Bottom Line Up Front, headline takeaways, the people-places-things grid, and next steps. The transcript stays underneath, untouched.

Trigger: phrases like *"summarize this,"* *"apply the summarizer,"* *"summarize this meeting,"* *"give me a BLUF,"* or any request for a structured summary of a conversation or note. If the user names a target file (e.g., a meeting note in `{daily notes folder}`), summarize that file in place. If no file is named, summarize the current conversation.

Like verbatim, this skill operationalizes a vault-wide pattern: short notes get the summary near the top; long notes get summary on top, `# Transcript` on the bottom (per the [[Vault Map]]).

# The Format

The output has four sections above a horizontal rule, with the verbatim transcript below it. Every section is required — no skipping, no reordering.

```markdown
In summary, {{1–2 sentence BLUF — the single most important thing, stated as a declarative}}

## Key Takeaways & Headlines

- **{{Headline as a one-line, bolded, declarative statement ending in a period.}}** {{One supporting sentence, at most two.}}
- **{{Next headline.}}** {{Support.}}

## Topics & Things

- **People**: {{names}}
- **Places**: {{locations, if relevant}}
- **Dates / Numbers**: {{key dates, deadlines, figures}}
- **Concepts / Things**: {{products, frameworks, tools mentioned}}

## Next Steps

- **{{Owner}}**: {{action, with deadline if known}}
- **{{Owner}}**: {{action}}

---

# Transcript

{{Verbatim transcript — preserved word-for-word per the [[verbatim]] skill rules}}
```

# Section Rules

### BLUF (Bottom Line Up Front)
- One paragraph. One or two sentences. No more.
- Starts with the literal phrase **"In summary,"** — this is intentional and overrides the [[style-guide-writing-AI]]'s general guidance against signposted summaries. The Summarizer's BLUF is a load-bearing convention, not AI filler.
- Captures the single most important takeaway. If the meeting had no real outcome, say that — don't pad.

### Key Takeaways & Headlines
- Each bullet is a **bolded, one-line declarative** ending in a period. Like a newspaper headline.
- Followed by 1 (at most 2) supporting sentences in plain prose.
- Order by importance, not chronology.
- 3–7 bullets is the healthy range. Fewer = under-synthesized; more = listicle-in-a-trench-coat.

### Topics & Things
- Compact reference grid — the searchable index for future-you.
- Use `**Label**: comma-separated values` format. Standard labels: People, Places, Dates / Numbers, Concepts / Things, External Tools. Adapt as the content demands.
- Don't repeat what's already in Key Takeaways. This is for proper nouns and reference data, not analysis.

### Next Steps
- One bullet per owner, format `**Owner**: action`.
- Include deadlines when known.
- If the meeting produced no actions, write `- None.` Don't fabricate.

# Workflow

### 1. Identify the target

- **Named file?** Read it. Locate the transcript. The summary goes above it; the transcript moves under a `# Transcript` H1 if it isn't already there.
- **Current conversation?** Apply the [[verbatim]] skill first to capture the raw exchange, then layer the summarizer format on top.
- **Long-form note without a transcript?** Just the four summary sections, no `# Transcript` block.

### 2. Confirm before editing existing files
Per `/me.md`: *"Always ask before making changes to existing files."* Draft the summary in chat, propose the placement, await approval. Only skip the ask if the user has already said "go," "proceed," or equivalent.

### 3. Preserve the transcript verbatim
The transcript section is governed by the [[verbatim]] skill's hard rule: **no summarizing, no edits, no omissions** in that block. The summarizer adds context above; it never touches the words below.

### 4. Apply the user's voice rules
The body of the summary follows [[style-guide-writing-AI]]:
- Avoid em-dash addiction, "delve," "real" as filler, "the X? a Y." rhetoricals.
- The required template elements (the "In summary," opener, bold-first bullets) are explicit overrides — keep them. Everything else stays clean.

### 5. Save and confirm
For an in-place edit, confirm filename and that the transcript is intact. For a new note, save to the location the source dictates (a meeting note stays in `{meetings folder}` or `{daily notes folder}`; a generated summary of a conversation goes to `AIOS/History/` per the Vault Map).

# Rules

- **Format is fixed.** BLUF → Key Takeaways → Topics & Things → Next Steps → `---` → `# Transcript`. Don't reorder.
- **"In summary,"** opens the BLUF. Always. Even though the style guide flags signposted summaries elsewhere, this opener is the skill's signature.
- **Bold-first bullets only in Key Takeaways and Next Steps.** Topics & Things uses `**Label**:` framing; the rest of the prose stays unbolded.
- **Never edit the transcript.** Summarizer adds; it doesn't subtract. If the source has a transcript, it's preserved verbatim.
- **No tags, ever.** Vault Map rule.
- **Ask before editing existing files.** `/me.md` rule.
- **Don't invent next steps.** If the conversation produced no actions, the section reads `- None.`

# Edge Cases

- **Transcript is missing or partial.** Run [[verbatim]] first if the conversation is still in context. If the source is a stub, note it: `_Transcript not captured at time of meeting._`
- **Source is a long doc, not a meeting.** Drop the `# Transcript` block. The four-part summary stands alone above the original content.
- **Multiple meetings in one file.** Summarize each under its own block; don't merge.
- **Confidential content.** Apply verbatim's redaction rule: replace secrets with `[REDACTED]` and note at the top of the transcript.
- **Source already has a partial summary.** Propose replacement, don't silently overwrite. Show Nick the diff first.

# Proper Examples

**"Apply the summarizer to `Calendar/Days/2026-05-07 Mtg LYT YouTube Sync.md`."**
→ Read the file. Draft BLUF + Key Takeaways + Topics & Things + Next Steps. Move the existing transcript content under a `# Transcript` H1. Show the draft, ask for approval, then write.

**"Summarize this conversation."**
→ Run [[verbatim]] first to capture the exchange. Save to `AIOS/History/YYYY-MM-DD Transcript <Description>.md` with the four-part summary above and `# Transcript` below.

**"Just the BLUF."**
→ Output only the `In summary, ...` line. Skip the rest.

# Improper Examples

- **Rewriting the transcript.** Defeats the pairing with [[verbatim]]. The transcript is immutable.
- **Skipping "In summary,"** because the style guide says signposted summaries are AI tells. The opener is intentional and overrides the general rule.
- **Padding the BLUF to a paragraph.** One or two sentences. If you need more, the headlines exist for that.
- **Inventing next steps from inferred intent.** If nobody said "I'll do X by Y," don't write it. Use `- None.` instead.
- **Burying the BLUF after a TOC, header image, or callout.** It's the first thing on the page, period.

---

Back to [[Skill Map]] | Pairs with [[verbatim]]

---

# Original Format Reference (Nick's source spec)

```

{{"most important aspect, aka BLUF, the Bottom Line Up Front, delivered as a statement, 1-2 sentences, starting with the line: In summary, "}}

## Key Takeaways & Headlines
{{"bulleted headlines as one-line, boldly encapsulated, declarative statements or insights (in bold) ending in a period, followed by 1 (at most 2) supporting sentences"}}

## Topics & Things
{{"bulleted list of - **Topics**, people, places, numbers, things & concepts."}}

## Next Steps

---

# Transcript

{{Verbatim transcript}}

```
