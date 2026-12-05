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
Welcome to the **🦾 AI OS Autobuilder System.** 

To create a robust and future-proof AI assistant, you only really need three core files: [[me]], [[Vault Map]], and [[Skill Map]]. That's it. This system will guide you through different auto-building processes that you can go through to set up each of these core files. 

---

What to expect:

- Every life is different. Instead of filling in a template, you get interviewed the way a thoughtful collaborator would — and you walk away with both a skill file *and* a working first artifact you can react to.

One cool way it works:

- The autobuilder is built to be AI-app agnostic. State is plain markdown (or JSON where needed), so the build is readable by any capable LLM. The skills it produces describe behavior in neutral language rather than naming a specific tool, and they fall back to numbered prose when tappable-option UI isn't available. Your build ports with you — *file over app, file over AI.*

---

When (and how) to use:

- When you're setting up your AI assistant for the first time and need the three core files in place.
- When your vault has grown or changed enough that one of the core files is out of date — re-run the relevant builder.
- When you want to capture a repeatable workflow as a new skill — run **skill-builder**.

When **not** to use:

- Before your vault has a settled folder structure. The builders read what's there. Run them once the bones are in place, not while you're still moving folders around.
- As a one-shot setup you forget about. The autobuilder is rerun-friendly by design — your me.md, Vault Map, and Skill Map should evolve with you.

How to use. Invoke by saying:

- "build my me.md" / "set up my AI briefing"
- "build my vault map navigation" / "build my vault map creation"
- "make a skill" / "let's make a skill"

Skills used:

- [[me-builder]] — builds your personalized [[me]].md. Scans your existing notes for identity content (principles, values, recurring thinkers) and combines it with a short setup interview.
- [[navigation-builder]] — builds the first half of the [[Vault Map]]: the folder tree your AI uses to navigate your notes.
- [[creation-builder]] — builds the second half of the [[Vault Map]]: the tables your AI uses to create notes following your templates and standards.
- [[skill-builder]] — the playbook your AI uses to create skills in a consistent format (and register them in the [[Skill Map]]).

The Autobuilder hand-off:

- When you're done, you have three living files: [[me]] at the root, [[Vault Map]] and [[Skill Map]] in `/AIOS/Maps/`. These are the three files every other system reads.
- Rerun any builder when the underlying material has changed enough to matter. **me-builder** re-reads your identity notes. **navigation-builder** rescans your folders. **creation-builder** rescans your templates. **skill-builder** adds new skills as you capture new workflows.

---

Good example:

- *"Build my me.md."* me-builder scans your vault for identity content — recurring thinkers, values, principles you've written about — then interviews you to fill the gaps and confirms the shape with you before writing the file.
- *"Let's make a skill."* skill-builder asks what the skill should do, what to call it, and where it fits in the Skill Map. You answer in plain language. It creates the skill file in `/AIOS/Skills/` and registers it in both places in the Skill Map.

Examples that are less good:

- *"Build me everything in one go."* The autobuilder is interview-driven on purpose — the friction is the point. Without your answers, the output is generic. Walk through each builder.
- *Running navigation-builder before your folders are stable.* It will scan what's there, which means a half-formed folder structure produces a half-formed map. Settle the bones first, then map them.
