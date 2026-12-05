---
up:
  - "[[Skill Map]]"
related:
  - "[[cascade]]"
created: 2026-05-09
collections:
  - "[[Skills]]"
rank: 3.8
status: Active
system:
  - "[[Janitor System]]"
triggers:
  - harmonize
  - harmonize this
  - harmonize this change
  - harmonize the family
  - align the family
  - align skill-builder
  - make the family match
  - propagate this pattern
  - sync this convention
dependencies: []
name: harmonize
description: Propagate a convention or pattern change across a family of related skills or notes — and to whichever meta-skill specifies the pattern. Use after editing a convention in one or two skills (heading name, label format, section ordering, frontmatter shape) to find and update siblings in the same system, plus the spec note (e.g. skill-builder) that documents the pattern. Distinct from cascade, which propagates filename renames; harmonize propagates internal shape. Always shows diffs before editing and waits for approval.
updated: 2026-05-10
---

# Harmonize

When a convention shifts in one corner of the vault, the rest of the family drifts out of step. This skill finds the family, surfaces the drift, and brings them back into alignment — including the meta-skill that specifies the pattern.

## When to use

Triggered when a *pattern* — not a name — has changed. Common cases:

- A section heading was renamed (e.g. `## User Answers` → `## User Q&A`) in one skill and peer skills should match
- A label format changed (e.g. statement-form `**Time zone:**` → question-form `**Time zone?**`)
- A YAML field's position or structure changed in one skill and the others should follow
- A workflow step was added or reordered, and the meta-skill (skill-builder) documents the old shape
- A new convention was ratified by use in two skills and the spec note hasn't caught up

If the user says "harmonize this change," "align the family," "make the daily skills match," "propagate this pattern," or any variation — fire this skill.

Distinct from [[cascade]]: cascade chases a *name*; harmonize chases a *shape*.

## Inputs to gather

- **The change** — what was before, what's after. Often visible from recent edits; if not, ask.
- **The seed file(s)** — where the new pattern already lives (the canonical version)
- **The family** — peer skills/notes that should match. Default scoping: the seed's `system:` field. Confirm before walking outside that scope.
- **The meta-skill** — whichever spec note documents the pattern (often [[skill-builder]] for skill-shape conventions, but could be a style guide or map). If unclear, ask.

If any of the above is unclear, ask before searching.

## Workflow

### 1. Identify the change

Pin down the before/after of the convention. Be precise — the diff may be a single label, a heading, or a structural reorder. If the change isn't obvious from recent edits, ask the user to state it in one line: "X was Y, is now Z."

### 2. Walk the family

Find every skill or note that should match:

- **Peer scope** — read each candidate's `system:` field; include only those that share the seed's system. Don't update unrelated systems by accident.
- **Meta-skill** — locate the spec note that documents the pattern. For skill-shape patterns, default to [[skill-builder]]. For MOC shape patterns, [[style-guide-MOC]]. Look for any other relevant "style-guides."
- **Read each member** to see whether it actually carries the convention. A skill that doesn't use the pattern at all isn't out of step — skip it.

### 3. Show diffs before editing

Report to the user:

- The change in one line (before → after)
- The family (count + path list)
- Per file: the proposed edit, shown as a diff or a clear before/after snippet
- Files in the family that don't carry the pattern (skipped, with reason)
- The meta-skill update separately — that one's load-bearing because it shapes future skills

### 4. Apply on approval

Edit the approved set. Use exact-string replacements. Verify each edit landed.

After editing, confirm:

- What changed in each file
- Whether the meta-skill update reflects the new pattern accurately
- Any drift surfaced during the walk that should be addressed in a separate pass

## Output

A short summary in chat (no file written by default):

```
Harmonize: <pattern> — <before> → <after>

Updated (N files):
- path/to/skill-a.md — heading renamed, labels reformatted
- path/to/skill-b.md — heading renamed
- AIOS/Skills/skill-builder.md — spec updated (template + First Run pattern)

Skipped (M files):
- path/to/skill-c.md — doesn't use this pattern

Drift spotted (optional):
- ...
```

## Rules

- **Show before editing.** Always present the diff list before applying. Existing-file rule from `/me.md`.
- **Default to peer scope.** Only walk skills/notes in the seed's `system:`. Confirm before crossing into another system.
- **Always include the meta-skill.** A pattern change that doesn't reach the spec note will drift back the next time a new skill is made. The meta-skill is the load-bearing update.
- **Don't fix unrelated drift in the same pass.** Surface it. Let the user decide whether to address it separately.
- **Match voice and texture.** When updating peer skills, preserve their tone and surrounding wording — only edit what the convention actually touches.
- **Skip files that don't carry the pattern.** Not every peer needs an update.

## Edge cases

- **No clear meta-skill exists.** The pattern lives only in usage, not in a spec. Flag it — the user may want to add a line to skill-builder or a style guide to lock the convention in.
- **Pattern change is partial across the family.** Some skills have already been updated, some haven't. Treat the updated ones as canonical; bring the laggards forward.
- **Two seeds disagree.** The two skills you'd treat as canonical are actually inconsistent with each other. Stop and ask which is the intended shape before walking the family.
- **Convention is style-guide-level.** The spec note isn't skill-builder but a style guide (e.g. MOC shape names, voice rules). Update the style guide as the meta-skill instead.
- **Cross-system pattern.** A convention that genuinely spans systems (e.g. all AI-facing skills use second person). Walk every system but show the scope clearly so the user can rein it in.
