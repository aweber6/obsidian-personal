---
up:
  - "[[Skill Map]]"
related:
  - "[[courier]]"
created: 2026-04-02
collections:
  - "[[Skills]]"
rank: 3.9
status: Active
system:
  - "[[Courier System]]"
triggers:
  - collate this note
  - collate the links
  - expand the links
  - summarize the linked notes
  - make this note standalone
  - add context for all links
  - full context
  - compile linked notes
  - resolve links
dependencies: []
name: collator
description: |
  Reads a note, finds every wiki-link in it, locates and reads each linked file, and appends a rich "Insights from Each Linked Note" section that summarizes each linked note — with emphasis on what's pertinent given the rest of the note's content. The result is a self-contained file that makes sense without access to the original vault. Use this skill whenever the user says "collate," "expand the links," "make this standalone," "add context for the links," "summarize the linked notes," "full context," or any variation of wanting a note's links resolved into inline summaries. Also trigger when the user is preparing a note to share outside their Ideaverse and the note has wiki-links that won't resolve for the recipient.
updated: 2026-05-10
---

# Ideaverse Collator

Takes a note full of wiki-links and makes it self-contained by reading every linked file and writing pertinent summaries inline.

## When to Use

When the user wants a note to stand on its own — typically before sharing it with someone who doesn't have access to their Ideaverse. Also useful when the user wants a consolidated view of everything a note references without clicking through dozens of links.

## Instructions

### Step 1 — Read the Source Note

Read the note the user specifies. Understand its purpose, topic, and what it's trying to accomplish. This context determines what counts as "pertinent" in each linked note.

### Step 2 — Extract All Wiki-Links

Find every `[[wiki-link]]` in the note. Deduplicate them. Ignore links to templates, base views, or purely structural notes (like `[[Projects]]` or `[[Skills]]` collections in YAML) unless the user specifically asks for them.

For links with aliases like `[[filename|display text]]`, use the filename to locate the file but use the display text as the section header.

### Step 3 — Locate and Read Each Linked File

For each wiki-link, search the Ideaverse to find the matching file. Use Glob to search broadly — files could be anywhere in the vault.

If a linked file can't be found, note it in the output as "File not found in vault" rather than silently skipping it.

For Excalidraw files (`.excalidraw`), don't try to read the raw JSON. Instead, describe what the file is based on its filename and any context from the source note.

### Step 4 — Write the Insights Section

Append a `# Insights from Each Linked Note` section at the bottom of the file. For each linked note, write:

- A `## Filename` header (using the note's actual title/filename)
- A body paragraph (or two, for rich notes) summarizing the file's contents with emphasis on what's relevant to the source note's purpose

The summaries should be written so that someone who has never seen the linked note gets the essential picture — not just "this note is about X" but the actual substance: key arguments, data points, frameworks, and insights that matter in context.

### What Makes a Good Collation Summary

- **Pertinence over completeness.** Don't summarize the entire linked note. Focus on what matters given the source note's topic. A marketing brief linked from a product positioning note should emphasize positioning insights, not every section of the brief.
- **Substance over description.** "Analyzes 236 testimonials and surfaces three transformation arcs: Lost→Found, Borrowed→Owned, Noise→Signal" is better than "A marketing document with customer research."
- **Specific numbers and quotes.** If the linked note has data, key lines, or frameworks — include them. These are what make the collation actually useful.
- **Flag the actionable.** If something in the linked note is directly actionable for the source note's purpose, call it out.

### Step 5 — Confirm Before Writing

Before appending the Insights section, tell the user how many links were found, how many were successfully located, and any that couldn't be resolved. Ask for confirmation before writing to the file.

## Output

The Insights section is appended directly to the source note. No separate file is created. The original content above the Insights section is never modified.

## Rules

- Never modify the original content of the note — only append.
- Always ask before writing. The user may want to review the list of links first.
- Skip YAML frontmatter links (like `collections`, `up`, `related`) unless the user says otherwise.
- If the source note already has an "Insights from Each Linked Note" section, ask the user whether to replace it or skip.
- Keep each summary to 1-2 paragraphs. If a linked note is genuinely thin, a single sentence is fine.
