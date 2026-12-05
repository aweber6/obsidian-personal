---
up:
  - "[[Skill Map]]"
related:
  - "[[navigation-builder]]"
  - "[[creation-builder]]"
created: 2026-07-27
collections:
  - "[[Skills]]"
rank:
status: Active
system:
  - "[[AI OS Autobuilder System]]"
triggers:
  - this doesn't fit my vault
  - this doesn't fit anywhere
  - help me extend my vault structure
  - brainstorm vault structure
  - where should this go in my vault
  - I need a new section in my vault
  - structure advisor
  - new note type idea
  - extend my vault
dependencies: []
name: structure-advisor
description: |
  A proposal-only thinking partner for extending vault structure. Triggered when the user has new content, a new kind of information, or a recurring need that doesn't cleanly fit the folders, note types, or templates documented in the Vault Map. Reads the Vault Map plus the actual folders and templates it references, checks whether the content genuinely doesn't fit before assuming it doesn't, then proposes options for extending the structure — a new note type and template, a new folder, a new frontmatter value, a new Atlas support-note category, or similar. Surfaces trade-offs and sprawl risk for each option. Never edits the Vault Map, never creates folders, templates, or notes — output is a proposal in chat only. If the user wants to formalize an approved proposal, hands off to navigation-builder, creation-builder, or skill-builder, since actually building structure is out of scope for this skill.
updated: 2026-07-27
---

# Structure Advisor

A brainstorming partner for the moments when something new doesn't fit the shape of the vault yet. Proposes how to extend the structure. Never builds it.

> [!todo] In progress — outside-framework reference not yet wired in
> Today, this skill reasons only from `/AIOS/Maps/Vault Map.md` — it can tell you whether new content fits the existing ACE/PARA-hybrid shape, but has no outside reference points when the answer is "no." The plan, tracked in `[[(pkm frameworks moc) build a PKM frameworks map of content to power structure-advisor]]`, is to give it a second source: a PKM Frameworks Map of Content (Zettelkasten, GTD, Johnny Decimal, digital gardens, PARA's Archive bucket, etc.), built via `[[sherpa]]`, so proposals can borrow specific outside patterns instead of only stretching the existing containers.
>
> Once that MOC exists at `Atlas/Maps/`, two edits land here:
> - Add the MOC's wiki-link under `dependencies:` in this file's frontmatter (same relationship `sherpa` has with `style-guide-MOC`).
> - Add a step to Phase 2 below: read the MOC and weigh outside patterns before finalizing proposed options.
>
> Until then, this skill is fully usable — it just only knows the shapes already in the vault.

## When to use

Triggered when the user has content, an idea, or a recurring need that doesn't map cleanly onto anything in the current Vault Map — a new kind of note, a category that doesn't have a home, a status or property that doesn't exist yet. Fires on phrases like "this doesn't fit my vault," "where should this go," "I need a new section," or "help me extend my structure."

Also fires proactively-adjacent: if the user describes new content mid-conversation and it's genuinely unclear where it belongs, offer structure-advisor rather than guessing a placement.

## When NOT to use

- **The content actually fits existing structure.** Don't invent new structure reflexively — check first (Phase 1). If it fits, say so and point at the existing note type or folder. Fitting existing structure is a valid, common outcome, not a failure of the skill.
- **The user wants the change actually built** — new folder created, template written, Vault Map edited. That's `[[navigation-builder]]`, `[[creation-builder]]`, or `[[skill-builder]]`, depending on what's being built. structure-advisor stops at the proposal.
- **The user wants a single new template for an already-defined note type.** That's a normal creation-builder-adjacent task, not a structural gap.

## Workflow

### Phase 1 — Understand the gap

1. Read `/AIOS/Maps/Vault Map.md` in full — folder structure, note types, templates, conventions.
2. Ask the user (if not already clear from context) what the new content actually is: a one-off, or something recurring? What shape does it take — free text, structured data, time-anchored, reference material? Why doesn't it seem to fit?
3. Check it against the existing structure honestly. Consider: is this actually a Support Note under an existing Area/Effort/Project? A new frontmatter value on an existing note type? A variant of an existing note type rather than a wholly new one?
4. **If it fits existing structure**, say so plainly, point at the specific note type/folder/property, and stop. Don't manufacture a proposal where none is needed.

### Phase 2 — Propose options

If the content genuinely doesn't fit, propose 1–3 concrete options. For each option, cover:

- **What it is** — new note type + template, new folder, new frontmatter/status value, new Atlas support-note category, etc.
- **Where it lives** — the Vault Map section that would need to change (Navigation half, Creation half, or both).
- **Trade-offs** — sprawl risk vs. clarity. A new top-level folder is heavier than a new frontmatter value on an existing type; say so.
- **How it would surface** — Dataview query, Home.md, a map note, or nowhere (orphaned) if not linked up.

Order options from lightest-touch to heaviest. Bias toward the smallest change that solves the actual problem — this vault already has real structure (Atlas/Calendar/Execution/x/AIOS); don't propose new top-level folders unless nothing else fits.

### Phase 3 — Stop

Present the proposal in chat and stop. Do not:

- Edit the Vault Map
- Create folders, templates, or notes
- Register anything in the Skill Map

If the user picks an option and wants it formalized, name the natural next skill:

- Folder or navigation change → `[[navigation-builder]]`
- New note type, template, or creation-rule change → `[[creation-builder]]`
- A new repeatable AI workflow → `[[skill-builder]]`
- A frontmatter/status value change with no folder or template impact → note that this may not need a builder skill at all — flag it as a small manual Vault Map edit and ask if the user wants it done directly.

Then stop. Building the approved change is a separate, explicit ask.

## Output

A chat message only — never a written file. Structure:

1. One line on whether the content fits existing structure or not.
2. If not: the 1–3 proposed options, lightest-touch first, each with what/where/trade-offs/surfacing.
3. A closing line naming the next skill if the user wants to formalize.

## Rules

- **Fit-check before proposal.** Never skip Phase 1. Proposing new structure when existing structure already covers the need is exactly the sprawl this skill exists to prevent.
- **Proposal only.** No file writes, no Vault Map edits, no note creation, under any circumstance — even if the user says "just do it." If the user wants it built, name the handoff skill instead.
- **Read the actual vault, not the Vault Map alone.** The Vault Map can drift from reality. Spot-check the folders/templates a proposal would touch before presenting it.
- **Lightest-touch first.** Order proposed options from smallest change to largest.
- **No phantom links.** Only wiki-link to notes and skills that exist.

## Edge cases

- **Vault Map is stale or missing sections.** Note the drift to the user, but still reason from what's actually in the folders — don't block the proposal on the Vault Map being perfectly current. Suggest `[[navigation-janitor]]` or `[[creation-janitor]]` separately if drift looks significant.
- **The gap is really a convention change, not new structure** (e.g., a new allowed value for an existing frontmatter field). Say so — this is often lighter than it looks, and may not need a full builder-skill formalization pass at all.
- **User pushes for the skill to just build the change.** Hold the line. Restate that this skill proposes only, and name the correct handoff skill.
