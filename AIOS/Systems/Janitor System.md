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
Welcome to the **🧹 Janitor System.** 

It keeps the whole AI OS system running smoothly, effectively and with minimal errors.

For example, you might change a a rule or convention in one skill and the four related skills stay the same. You might move a folder, but the Vault Map keeps pointing at the old path. None of this might break anything immediately, but this is "death by a thousand paper cuts." Slowly, your AI OS is becomes less reliable, and your trust in it erodes. 

The Janitor System keeps your AI OS trustworthy by running two types of actions on your behalf:

- *Actions that propagate changes*. When you make a change in one place and want it reflected everywhere it touches. `cascade` for renames, `harmonize` for conventions.
- *Actions that audit the health of AI OS and fix it accordingly*. When you want to spot drift you didn't introduce on purpose. The three initial `-janitor` skills audit the Vault Map (`navigation-builder` and `creation-builder`) and the Skill Map (`skill-builder`) against the actual state of the vault.

---

When (and how) to use:

- Right after renaming a note or moving a file — run **cascade**.
- Right after changing a convention in one skill (heading name, label format, frontmatter shape) and you want the family to match — run **harmonize**.
- Periodically, or after big reorganizations — run the audits (**navigation-janitor**, **creation-janitor**, **skills-janitor**).

When **not** to use:

- As a substitute for clear naming up front. The janitors clean drift; they don't prevent it.
- When you're not ready to approve diffs. Every janitor reports first and waits for approval. If you don't have a few focused minutes, come back when you do.

How to use. Invoke by saying:

- "cascade this rename"
- "harmonize this change"
- "audit navigation" / "audit templates" / "audit skills"

Skills used:

- [[cascade]] — propagates a name change after a rename. Updates wiki-links in body text, frontmatter values, path strings, and scheduled task prompts. Skips dated history files.
- [[harmonize]] — propagates a convention change across a family of skills or notes (heading name, label format, section order, frontmatter shape). Also updates the meta-skill that documents the pattern.
- ---
- [[navigation-janitor]] — audits the "How to Navigate your Folder Structure" half of the Vault Map against the actual folder tree. Catches folders not documented and rows pointing at folders that no longer exist.
- [[creation-janitor]] — audits the "How to Create Notes Properly" half of the Vault Map against the actual templates folder. Catches templates not in any table and rows pointing at templates that don't exist.
- [[skills-janitor]] — audits skill files against the Skill Map and the skill-builder schema. Catches frontmatter drift, phantom links, retired skills still listed, and Skill Map entries pointing at deleted skill files.

The Janitor hand-off:

- Every janitor reports first, waits for approval, then edits. No silent rewrites.
- `cascade` and `harmonize` are change-driven — you trigger them right after making the change they propagate.
- The three `-janitor` skills are state-driven — you run them periodically, or after a reorganization, and they tell you what drifted.

---

Proper Examples:

- *"I renamed [[Old MOC Name]] to [[Guitar MOC]]. Cascade it."* Cascade finds the 14 places that reference the old name (12 wiki-links, 2 frontmatter entries), reports them, waits, and updates on approval.
- *"I just changed the section header in `daily-brief` from `## Today` to `## Today's Focus`. Harmonize the family."* Harmonize finds the same header in `daily-log` and `weekly-review`, updates them, and updates the skill-builder spec that documents the pattern.
- *"Audit my skills."* `skills-janitor` finds three drift issues — one phantom link, one Skill Map entry pointing at a deleted skill, and one skill with the wrong `system:` field. Reports first.

Improper Examples:

- *Running cascade on a rename you haven't done yet.* Cascade works on the after state. Rename first, then cascade.
- *Approving every diff without reading.* The janitor is fast, but you're still in charge of the vault. If a diff looks wrong, say so.
- *Using harmonize to invent a new convention.* Harmonize propagates a convention that already exists somewhere. To establish a new one, edit the spec skill first, then harmonize from there.
