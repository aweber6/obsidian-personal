---
up:
  - "[[Skill Map]]"
related:
  - "[[courier]]"
created: 2026-05-08
collections:
  - "[[Skills]]"
rank: 3.4
status: Active
system:
  - "[[Courier System]]"
triggers:
  - sanitize this
  - sanitize this note
  - sanitize this for sharing
  - sanitize for LYAI
  - make a shareable version
  - prep this for sharing
  - scrub this for sharing
  - redact personal details
  - clean this for public
  - share-safe version
dependencies: []
name: sanitize
description: |
  Duplicate a note and produce a shareable version with personal details abbreviated, flagged, or removed. Full names get auto-shortened to first name + last initial. Personal references (family, friends, journals, memories, experiences) get flagged for the user's judgment. Never modifies the source — always works on a duplicate. Use when preparing a note for a course, blog post, public share, or any external audience where the original's personal layer should not travel with it.
updated: 2026-05-10
---

# Sanitize

A skill for preparing a note to leave the private Ideaverse. Duplicates the source, applies obvious privacy edits automatically, surfaces judgment calls for the user. The original stays untouched.

## When to use

- Preparing a note for a paid product, course, or other external share (e.g., LYAI).
- Posting an MOC, essay, or working note to a public channel.
- Sharing a working note with someone outside the user's primary circle.
- Anytime the user says "sanitize," "scrub," "make a shareable version," "redact," or similar.

## When NOT to use

- The note is already public-facing and was written for an external audience.
- The user wants the personal layer included intentionally (memoir, vulnerable share).
- The user only wants a structural extract — use a different skill (excerpt, collator) instead.

## Workflow

### 1. Confirm source and destination

Ask the user to confirm:

- **Source file** — the note to sanitize.
- **Destination path** — where the sanitized duplicate should live. Default: same folder as the source, with ` (sanitized)` appended to the filename (e.g., `Guitar MOC.md` → `Guitar MOC (sanitized).md`). The user can specify a different folder (e.g., `Efforts/Works/LYAI/`) or filename.

If the destination already exists, ask whether to overwrite or pick a new name.

### 2. Duplicate the file

Copy the source verbatim to the destination. Confirm the duplicate exists before doing any sanitization. The source is now off-limits — never touch it again in this run.

### 3. Scan and categorize

Read the duplicate. Identify items in two buckets.

**Auto-applied (deterministic, obvious):**

- **Full names → first name + last initial.** "Juan Caicedo" → "Juan C." Exception: well-known public figures (musicians, authors, historical figures, public YouTubers) stay full unless the user says otherwise. If unsure whether someone is public, flag rather than auto-apply.
- **Phone numbers, email addresses, street addresses** → redact to `[redacted]`.
- **Specific home or workplace coordinates** if not relevant to the topic → flag.

**Flagged for user input:**

- **Family member references** — partner, parents, siblings, children. By name or by relation.
- **Close friend references** — first names without context, ceremony participants, inner-circle people.
- **Personal journal passages** — first-person reflections on private experiences (relationships, health, family dynamics, spiritual events).
- **Specific personal experiences and memories** — ceremonies, retreats, illnesses, relationship moments.
- **Health details** — diagnoses, supplements, body issues, mental health.
- **Spiritual / private practice content** — ceremony details, prayer practices, deep beliefs.
- **Internal project codenames or private references** — code-words for ongoing work, internal team handles, financial figures.
- **Specific dollar amounts** related to personal income, purchases, or financial state.

When in doubt, flag rather than auto-apply.

### 4. Apply auto-changes

Make the auto-applied changes to the duplicate. Track each change for the report.

### 5. Present two lists

Show the user:

**A. Auto-applied changes (already done):**

```
- "Juan Caicedo" → "Juan C." (3 occurrences)
- "[redacted email]" — email address removed (1 occurrence)
- ...
```

**B. Flagged for user input (NOT yet changed):**

For each flagged item, present:
- The original text (with surrounding context, ~1 sentence)
- A category label (Family / Friend / Journal / Memory / Health / Spiritual / Private)
- A suggested handling (keep, abbreviate, paraphrase, remove, or rewrite)
- Wait for the user's call

```
- "For Cynthia." (Family — partner)
  Suggested: keep as "For C." or remove. User?
- "intergenerational healing connecting to Dad"  (Family + Personal experience)
  Suggested: paraphrase to "an intergenerational healing moment" or remove.
- ...
```

### 6. Apply approved changes

For each flagged item, apply the user's chosen handling. Track each in the change report.

### 7. Show final diff and confirm

Show a summary:
- Total auto changes applied
- Total flagged items addressed (and how each was resolved)
- Path to the final sanitized file

Ask for final approval. Once approved, the run is done.

## Output

- **Sanitized file** at the chosen destination (default: same folder as source, ` (sanitized)` appended).
- **Change report** in chat showing both lists and final resolutions. Optionally save the report to `AIOS/History/YYYY-MM-DD Sanitize Report — <Source>.md` if the user requests a record.

## Rules

- **Never modify the source file.** Source is read-only for this skill, full stop.
- **Auto-apply only the obvious.** When in doubt, flag.
- **Public figures stay full.** Bob Dylan, Jimi Hendrix — keep. Private acquaintances — abbreviate or flag.
- **Show every change.** Auto-applied and flagged. The user should never wonder what happened.
- **Preserve structure.** Frontmatter, AI banner, headers, callouts, wikilinks — unchanged unless they contain personal data.
- **Wikilinks pointing at personal notes** (e.g., a note about a partner, a private journal entry, an internal project) — flag. The link itself may need to become plain text, or the destination note may need to be re-pointed to a public version.
- **No phantom edits.** Don't introduce new content during sanitization — only remove, abbreviate, or paraphrase what's already there.

## Edge cases

- **The source has multiple personal layers** (e.g., a journal entry inside an MOC). Suggest sanitizing the whole entry rather than line-by-line.
- **The source is already a draft for an external audience.** Skip — return early with "this note already reads as external; sanitize may not be needed. Confirm?"
- **The destination overlaps with the source's own folder structure** (Atlas/Personal/, Calendar/Days/, etc. — places where the personal layer is the point). Suggest a destination outside those folders.
- **The user asks to sanitize in place** (no duplicate). Refuse. The skill always works on a duplicate. Direct them to edit the source manually if that's what they want.

## Proper Examples

**"Sanitize my Topic MOC for sharing."**
→ Duplicate `{MOC Folder}/Topic MOC.md` to `{MOC Folder}/Topic MOC (sanitized).md` (or destination of user's choice).
→ Auto-apply: "Jane Doe" → "Jane D." Auto-apply: any phone numbers or email addresses → `[redacted]`.
→ Flag: family member names, close friend references, journal passages, private experiences, health details, internal project codenames.
→ User decides each.
→ Show final diff. Confirm.

**"Scrub this conversation for sharing on the blog."**
→ Same workflow, different audience. Same rules apply.

## Improper Examples

- **"Sanitize this in place."** Refuse. Always duplicate.
- **"Sanitize this and post it for me."** Refuse the auto-post. Sanitize is preparation only — public posting is a separate, explicit user action.
- **Auto-removing a name without flagging when the name might be a public figure.** Always flag rather than auto-remove for ambiguous cases.

---

Back to [[Courier System]] | [[Skill Map]]
