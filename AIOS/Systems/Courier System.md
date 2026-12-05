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
Welcome to the 🚚 **Courier System.** It transforms private notes into sanitized, shared notes.

Your ideaverse is private by default. Most notes are written in your shorthand, with personal details, half-finished thoughts, and wiki-links that only mean something inside your vault. The Courier System is how a private note becomes a shareable note—without you having to copy-paste and edit by hand each time.

Depending on how you want to share, here's what the Courier System can do for you.

- **Sanitize**: Strip or flag the personal stuff (names, journal references, family) so the note is safe to share.
- **Collate**: Resolve the wiki-links so the recipient doesn't see [[broken brackets]] pointing at notes they can't access.
- **Courier**: Duplicate the finished note to the destination (a team vault, a course folder, or wherever else it's going).

You'll definitely want to imagine what additional skills you can add to the Courier System, such as sharing a note from your Ideaverse to an email draft or to Google Drive, for example.

---

When (and how) to use:

- You're sending a note to a teammate who doesn't have your vault — run **courier** (with **collator** first if the note has wiki-links).
- You're preparing a note for a course, blog post, or any public-facing audience — run **sanitize** first.
- You want a self-contained version of a hub-style note that's heavy on wiki-links — run **collator** to inline the link summaries.

When **not** to use:

- For your own private notes that aren't going anywhere. The Courier System is for outbound notes. Internal work stays as-is.
- As a way to mass-export. Every share is intentional. If you're moving the whole vault, you're not couriering — you're publishing.

How to use. Invoke by saying:

- "sanitize this for sharing"
- "collate the links" / "make this standalone"
- "courier this to the team vault" / "send this to the team"
- "send this with full context" — runs collator first, then courier

Skills used:

- [[sanitize]] — duplicates the note and produces a shareable version. Full names → first name + last initial. Personal references get flagged for your judgment. Never modifies the source.
- [[collator]] — reads the note, finds every wiki-link, locates each linked file, and appends summaries of each linked note. Result: a self-contained file that makes sense without your vault.
- [[courier]] — duplicates the (sanitized or collated) note to another ideaverse, like a team vault. Resolves paths, confirms the destination, and preserves the file intact.

The Courier hand-off:

- Every Courier skill works on a **duplicate**. Your source note never moves and never changes. You always have the original.
- The skills compose: sanitize → collate → courier is the full pipeline for a polished outbound share. Run only the steps you need.
- The destination always confirms before the write. If a team folder doesn't exist, the courier asks first.

---

Proper Examples:

- *"Send this to the team vault with full context."* Collator inlines the wiki-link summaries, then courier copies the enriched file to the team vault. The teammate gets a self-contained note that doesn't depend on your vault to read.
- *"Sanitize this for the course."* Sanitize duplicates the note, swaps "Maya" for "M.", flags two journal references for your call, and produces a `(shareable)` version sitting next to the original.
- *"Collate this MOC."* Collator reads the 18 wiki-links in the MOC and appends a one-paragraph summary of each at the bottom. The original is untouched; the new file is ready to share.

Improper Examples:

- *Running courier without sanitizing a personal note first.* The teammate didn't ask to read about your weekend journal. Sanitize first.
- *Editing the source after couriering.* Once it's in the team vault, it's there. If you want to update it, run the pipeline again.
- *Treating collator as a permanent fix.* The inlined summaries are a snapshot. If the linked notes change later, the collated file doesn't update. Re-run when it matters.
