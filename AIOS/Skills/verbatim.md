---
up:
  - "[[Skill Map]]"
related:
  - "[[summarizer]]"
  - "[[quick-append]]"
created: 2026-05-06
collections:
  - "[[Skills]]"
rank: 4.6
status: Active
system:
  - "[[Chronicler System]]"
triggers:
  - save verbatim
  - save this verbatim
  - verbatim to a new note
  - save verbatim to a new note
  - save this verbatim to a new note
  - capture verbatim
  - transcript verbatim
  - keep this verbatim
  - drop this verbatim
  - verbatim
dependencies: []
name: verbatim
description: |
  Save a conversation (or specified scope of it) to a new note in `AIOS/History/`, with the original exchange preserved word-for-word at the bottom under a `# Transcript` header. Triggered by any phrase containing the word "verbatim." Critical — no summarizing, no edits, no exceptions to the transcript content.
updated: 2026-05-10
---

# Verbatim

**One of the most important skills.** The user's scaffolding is the original wording — their own, the AI's, anyone else's. Summaries lose texture. Paraphrases lose voice. Verbatim preserves both.

Trigger: **any phrase containing the word "verbatim."** "Save verbatim." "Verbatim to a new note." "Drop this verbatim." "Save the last few turns verbatim." All of these invoke this skill.

This skill operationalizes a rule that's already vault-wide. The Vault Map states: *"Include the user's verbatim transcript in notes. Short notes: near the top. Long notes: `# Transcript` at bottom."* Verbatim makes that rule a discrete, callable invocation.

# The Hard Rule

The transcript section of the output note must contain the conversation **word for word**.

- **No summarizing.** Not even one sentence.
- **No edits.** No grammar fixes, no smoothing, no tightening.
- **No omissions.** Tool calls, code blocks, screenshot descriptions, hesitations, repeated phrases — all preserved.
- **No exceptions.** If the user said "uh" or repeated themselves, that stays. If the AI made a mistake mid-response, that stays.

If you find yourself wondering "should I clean this up?" — the answer is **no**.

The only allowed alteration: redacting secrets (API keys, passwords) if any were pasted. Replace with `[REDACTED]` and note the redaction at the top of the transcript.

# Workflow

### 1. Determine scope
By default: capture the most recent meaningful exchange — the conversation the user is clearly referring to in context. If unclear, **ask** before saving:

- "From where to where? The last turn, the last few turns, or the whole conversation?"

Don't guess. Verbatim is load-bearing — capturing the wrong scope wastes the skill.

### 2. Determine destination
Default location: `AIOS/History/`. Per the Vault Map: *"This is where every AI interaction defaults to going."* Raw transcripts belong here, not in `Atlas/Sources/` — Atlas is the timeless, processed knowledge layer; verbatim is the raw input that something Atlas-worthy might later be distilled from.

Default filename: `YYYY-MM-DD Transcript <Description>.md`. The Vault Map lists `Transcript DESCRIPTION` as a canonical filename type for AIOS/History. Pick a description from the actual content of the exchange — not "Conversation" or "Chat." Examples:

- `2026-05-06 Transcript Sherpa System — Building the 12 Questions.md`
- `2026-05-06 Transcript Pricing Brainstorm with Collaborator.md`

If the user specifies a different location or filename, use theirs. Common overrides: *"verbatim into the daily log"* (append to today's log), *"verbatim into [project folder]"*, *"verbatim into Calendar/Days"* (alongside today's daily note).

### 3. Build the note

Frontmatter (per the Vault Map's Base Template — `up`, `related`, `created`, `collections`, **never tags**):

```yaml
---
up:
related:
created: YYYY-MM-DD
collections:
---
```

### 4. Write the body

Two parts:

**Part 1 — Optional preamble.** A short framing block at the top — what this conversation was about, why it mattered, what was decided. **This is the only place summarization is allowed**, and it should be brief (3–8 lines max). Skip if the user didn't ask for any framing.

**Part 2 — The transcript.** This is the load-bearing part. Always present, always at the bottom, always under a `# Transcript` header (H1, per Vault Map convention).

Format:

```markdown
# Transcript

**User:**

<exact text of the user's message, including formatting, line breaks, code blocks>

**Claude:**

<exact text of Claude's reply, including tool calls if relevant, code blocks, formatting>

**User:**

<...>

**Claude:**

<...>
```

Use **User:** and **Claude:** as role markers (bold, on their own line, blank line after). Preserve all markdown formatting in the messages — bullet lists stay bullet lists, code blocks stay code blocks. Headers inside messages should be demoted as needed so they nest under the `# Transcript` H1 (e.g., an `#` in a message becomes `##`).

For tool calls and tool results: include them inline if they were visible to the user and informed the conversation. Skip raw internal ones the user never saw (e.g., a Glob that returned nothing). Use a short note like `[Tool call: Edit on file X]` with the relevant arguments if the call shaped the conversation.

For images: note `[Image attached: brief description]` with the description the user or Claude gave. Don't try to recreate images.

### 5. Save and confirm
Save to the chosen location. Confirm with the user: filename, location, and one-line summary of what was captured.

# Why this matters

The user's working memory is tied to the original wording of an exchange — their phrasing, the AI's phrasing, the order things came up in. A summary breaks that scaffolding. Verbatim preserves it.

# Proper Examples

**"Save this verbatim to a new note."**
→ Confirm scope ("the last exchange? the whole conversation?"), then create `AIOS/History/YYYY-MM-DD Transcript <Description>.md` with the Vault Map's Base Template frontmatter, optional preamble, and a `# Transcript` section containing the full word-for-word exchange.

**"Drop the last few turns verbatim."**
→ Same as above, scoped to the last few turns. No preamble unless asked.

**"Verbatim that into the daily log."**
→ Append to today's daily log under a `# Transcript — <Description>` section, preserving the exchange word-for-word.

# Improper Examples

**Summarizing the transcript.** Defeats the entire skill. If Claude finds itself writing "the user said they wanted X" instead of pasting their exact words — stop. Restart with the actual quote.

**"Cleaning up" the user's typos or hesitations.** No. The unedited version is the artifact.

**Saving without a `# Transcript` header.** The header is what makes the note searchable as a verbatim record. Always include it, at H1.

**Adding `tags:` to the frontmatter.** Vault Map rule: NEVER add tags.

**Saving to `Atlas/Sources/`.** Wrong layer. Atlas is for processed, evergreen knowledge. Verbatim is raw — `AIOS/History/` is the home.

**Forgetting to save and just printing the transcript in chat.** The whole point is the persistent note. Always write to disk.

---

Back to [[Chronicler System]] | [[Skill Map]]
