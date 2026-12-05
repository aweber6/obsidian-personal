---
up:
  - "[[Skill Map]]"
related:
  - "[[skills-janitor]]"
created: 2026-05-05
collections:
  - "[[Skills]]"
rank: 4.7
status: Active
system:
  - "[[AI OS Autobuilder System]]"
triggers:
  - make a skill
  - make me a skill
  - create a skill
  - new skill
  - draft a skill
  - skill for
  - let's make a skill
  - I want to capture this as a skill
dependencies: []
name: skill-builder
description: Creates a new single-file Markdown skill in /AIOS/Skills/, fills the required YAML frontmatter, and registers it in the Skill Map under the right system. On first run (when the Skill Map note does not yet exist), bootstraps the Skill Map from a starter scaffold before creating the requested skill. Use when the user wants to capture a repeatable workflow as a named skill in their Ideaverse.
updated: 2026-05-11
---

# Skill Builder

A skill for creating skills. Captures a repeatable workflow into a properly-formatted, properly-registered Ideaverse skill — so the conventions the user has spread across `me.md` and the Skill Map don't get missed.

## When to use

Triggered when the user says something like "make a skill for X," "I want to capture this as a skill," or "draft a skill." Run this instead of free-handing the file — the rules are easy to miss otherwise.

## Inputs to gather

Before writing the file, confirm with the user:

- **Purpose** — what does the skill do, in one sentence?
- **Triggers** — phrases the user (or future-AI) would actually say to invoke it
- **System** — which existing System this skill belongs to (e.g. `[[Daily Trident System]]`, `[[Sherpa System]]`, `[[Janitor System]]`, `[[Courier System]]`, `[[Chronicler System]]`, `[[Rock Tumbler System]]`, `[[AI Autobuilder System]]`). Leave blank if no existing system fits — don't invent one.
- **Dependencies** — required MCPs, APIs, or tools (Gmail MCP, Calendar MCP, etc.)
- **Steps / structure** — the actual workflow the skill encodes

If any of the above is missing, ask. Don't guess.

## Workflow

0. **Bootstrap the Skill Map if it doesn't exist** (first-run only).

   Before reading the source-of-truth references in Step 1, check whether `/AIOS/Maps/Skill Map.md` exists. If it does, skip ahead to Step 1.

   If it doesn't, this is the user's first time running skill-builder. They're about to ship their first skill, and the Skill Map is the registry where every skill they ever build gets listed. Build the Skill Map first, then proceed.

   **Welcome announcement template:**

   > *"Hey there. You're about to create your first skill — but you don't have a Skill Map yet. The Skill Map is the registry where every skill you build gets listed so your AI knows what's available. I'll create it at `/AIOS/Maps/Skill Map.md` now from a starter scaffold, then we'll build the skill you asked for and register it there. One-time setup."*

   Write the starter scaffold (see **Appendix — Starter Skill Map Scaffold** at the bottom of this skill) to `/AIOS/Maps/Skill Map.md`. Substitute today's date in `created:`. The scaffold ships with empty registry sections (the user's first skill will be the first entry). The skill schema itself lives in this file (skill-builder), not in the Skill Map — single source of truth.

   Announce the destination:

   > *"Skill Map created at `/AIOS/Maps/Skill Map.md`. Now building the skill you requested and registering it there."*

   Proceed to Step 1.

1. **Read the source-of-truth references first** — `/me.md`, `/AIOS/Maps/Vault Map.md`, `/AIOS/Maps/Skill Map.md`. Confirm no existing skill already does what's being asked. If there is one, propose extending it instead of creating a duplicate.

2. **Pick a name.** Kebab-case. Verb-noun is the preferred pattern (`daily-brief`, `email-review`, `screenshot-renamer`, `ideaverse-courier`). The filename and the YAML `name` field must match exactly.

3. **Pattern-match an existing skill** in the same system (or with similar shape) as a structural template. For a daily routine, mirror `daily-brief.md`. For a janitor utility, mirror `skills-janitor.md`. For a Sherpa-shaped skill, mirror `sherpa.md`. Match section ordering and voice.

4. **Write the file at** `/AIOS/Skills/{skill-name}.md` using the YAML frontmatter below. Never as a `.skill` bundle. Never as a subdirectory. Never anywhere else.

5. **Skill-registration.** A skill that isn't in the Skill Map effectively doesn't exist for AI navigation. Every new skill MUST be registered in `/AIOS/Maps/Skill Map.md` under BOTH of its H1 sections — never one, never zero.

   **H1 #1 — `# Skills grouped by System (with one-liners)`**
   A single-line entry:
   ```
   - [[skill-name]]: One-line description of what it does.
   ```

   **H1 #2 — `# Skills as Expanded List`**
   The full entry block:
   ```
   - [[skill-name]]:
     - **Description**: ...
     - **Triggers**: `trigger one`, `trigger two`
     - **Dependencies**: — (or list)
     - **Path**: `/AIOS/Skills/skill-name`
   ```

   Within each H1, the skill's YAML `system:` field determines which subsection to file under. `system: [[Janitor System]]` → file under "Keep things working" in both H1s. If no existing system fits, register under EXTRA or User Only in both H1s — don't invent a new system without asking.

6. **Show the new skill to the user** before declaring it done. Skills are voice-sensitive — the user should approve the description and triggers, since description is how AI decides whether to fire it.

## Required YAML frontmatter

Every new skill starts with this block:

```yaml
---
up:
  - "[[Skill Map]]"
related:
created: YYYY-MM-DD
collections:
  - "[[Skills]]"
rank:
status: Active
system:
  - "[[System Name]]"
triggers:
  - trigger phrase one
  - trigger phrase two
dependencies: []
name: skill-name
description: |
  What the skill does and when to use it. Be specific—this is how AI decides whether to trigger the skill. Do not use colons; they break the YAML frontmatter.
updated: YYYY-MM-DD
---
```

Field notes:

- `up:` — single value, points at `[[Skill Map]]`
- `related:` — sibling skills in the same system (max ~2). Janitorial only — don't liberally cross-link
- `rank:` — empty unless flagship-level (daily-brief is rank 1)
- `status:` — `Active` for new skills; `Draft` if not yet ready; `Retired` once superseded
- `system:` — wiki-link to the parent System the skill belongs to (e.g. `[[Daily Trident System]]`, `[[Sherpa System]]`). Leave the field empty if the skill doesn't belong to an existing system — never invent one. Per the no-phantom-links rule, the linked System note must already exist.
- `description:` — **the most load-bearing field.** AI reads it to decide whether to trigger the skill. Vague description = silent skill.

## Body structure (after the frontmatter)

No rigid template, but most skills include:

- **Tagline** — one short line right after the H1, summarizing the skill in the user's voice
- **User Q&A** (when the skill has first-run callouts) — a section near the top, immediately after the tagline, that records the user's answers to the first-run callouts so they persist across runs.
- **First-run callout** (when applicable) — a `> [!question] Ask on first run` block where the relevant configuration is needed. See [[autobuilder-internal]] for the pattern.
- **When to use / Inputs** — what triggers it, what it needs
- **Workflow / How it works** — numbered steps the AI follows
- **Output** — what gets produced and where
- **Rules** — bright-line do's and don'ts
- **Edge cases** — degraded modes (weather unavailable, calendar outage, etc.)

Match the voice of surrounding skills. Terse, second-person ("you"), no AI tropes (see `style-guide-writing-AI`).

### The User's "First Run"

When a skill depends on user-side configuration (file paths, connectors, prerequisite notes, naming conventions), use the **First Run** pattern — two paired sections that work together:

1. **`## User Q&A` section near the top of the body**, right after the tagline and before the first body section (Principles, When to use, etc.). Records the user's answers so they persist across future runs. AI reads this section on every invocation to know how the skill is configured. Placement matters — keeping it near the top means anyone reading the skill (future user, future AI) sees the configuration before the workflow that depends on it. Format:

```markdown
## User Q&A

A record of the user's answers to the first-run questions. Once configured, these persist across runs.

- **[Question topic]?** [user's answer]
- **[Question topic]?** [user's answer]
- ...
```

2. **`> [!question] Ask on first run` callouts** placed wherever the relevant configuration question naturally arises in the body (next to the input, schedule, output section, etc.). On first invocation, AI walks the user through these, then writes their answers into the **User Q&A** section above. Drafted by [[autobuilder-internal]].

The pair is symmetric — every `[!question] Ask on first run` callout in the skill should have a corresponding bullet in the User Q&A section. The bolded label is phrased as a question (ending in `?`), and the user's answer follows. When a question is unanswered, leave the bullet with `TK` as the placeholder.

## Rules

- **One file, one skill.** Never `.skill` bundles, subdirectories, or split files.
- **The Skill Map is the registry.** A skill that isn't in the Skill Map effectively doesn't exist for AI navigation. Always register.
- **The skill file is the source of truth.** Scheduled-task prompts should be thin and point at the skill — never duplicate the workflow into a cron prompt.
- **Don't duplicate vault rules.** If a convention lives in `/me.md` or the Vault Map, refer to it. Don't repeat it in the skill.
- **Triggers are voice-sensitive.** Use the actual phrases the user would say, not abstract command names.
- **Never invent links.** Per the user's rule, every `[[wiki-link]]` in frontmatter or body must point to a note that actually exists.

## Edge cases

- **Skill already exists in different form.** Propose extending the existing one. Don't create twins.
- **Skill spans multiple systems.** Pick the strongest system fit as the primary `system:` entry; cross-link siblings via `related:`. The `system:` field accepts a list if a skill genuinely belongs to more than one.
- **Skill is experimental.** Set `status: Draft` until ready for prime time.
- **No clear system fit.** Leave `system:` empty and register the skill under EXTRA or User Only in the Skill Map. Don't invent a new System without asking the user.
- **Skill Map exists but is malformed** (missing one of the two H1 registries). Step 0 only fires when the file doesn't exist at all. Repair of an existing-but-broken Skill Map is `[[skills-janitor]]`'s job — don't try to fix mid-skill-build.

---

# Appendix — Starter Skill Map Scaffold

The structural template Step 0 writes when the Skill Map doesn't yet exist. Everything below the next `---` separator through the end of this file is the literal content to write to `/AIOS/Maps/Skill Map.md`. Substitute today's date in `created:`. The two registry sections (one-liners + expanded list) start empty — the user's first skill will be the first entry. The skill schema is NOT duplicated into the Skill Map — it lives in this file (skill-builder) as the single source of truth.

---

```yaml
---
up:
  - "[[me]]"
related:
  - "[[Vault Map]]"
created: YYYY-MM-DD
collections:
---
```

These are all the defined skills you can use on my behalf. All skills live in `/AIOS/Skills`.

> [!computer] [[me|me.md]] | [[Vault Map]] | **[[Skill Map]]**

- [[me|me.md]] – `/me.md` – Your briefing on who I am, how I think, and how to interact with me.
- [[Vault Map]] – `/AIOS/Maps/Vault Map` – Your manual to navigate & work in my ideaverse.
- [[Skill Map]] – `/AIOS/Maps/Skill Map` – All the defined skills you can utilize on my behalf.

# Skills grouped by System (with one-liners)

This section lists every skill and gives a one-line description. Skills are grouped by the system (or core activity) they belong to.

*(Skills will be added here as they're built. The first one lands right after this scaffold is created.)*

# Skills as Expanded List

This expanded list is maintained and utilized by AI to understand the triggers it needs to be aware of and the dependencies that some skills have.

*(Skills will be added here as they're built.)*

---

# End of Skill Map

Go to [[Vault Map]].

---
