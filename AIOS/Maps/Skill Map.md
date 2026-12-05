---
up:
  - "[[me]]"
related:
  - "[[Vault Map]]"
  - "[[Skill Map]]"
created: 2026-01-01
collections:
---
This is your AI's playbook of skills and systems it can use on your behalf.

All skills live in the `/AIOS/Skills` folder.

> [!computer] [[me|me.md]] | [[Vault Map]] | **[[Skill Map]]** 

- [[me|me.md]] – `/me.md` – AI's briefing on who you are and how to interact with you.
- [[Vault Map]] – `/AIOS/Maps/Vault Map` – AI's manual to navigate & work in your ideaverse.
- [[Skill Map]] – `/AIOS/Maps/Skill Map` – All the defined skills AI can utilize on your behalf. 

A few additional notes for the human user:

- This skill map is completely functional for you to immediately use. You won't have to set it up like you did for `me.md` and `Vault Map`.
- Make sure to check out the included [[Skills]] collection. It shows all of your skills in a special base view.

# Skills grouped by System (with one-liners)
This section lists every skill and gives a one-line description. When possible, skills are grouped by the system (or core activity) they are a part of.

##### 🦾 [[AI OS Autobuilder System]]: Build your AI Assistant
- [[me-builder]]: Builds the your personalized [[me]].md file.
- [[navigation-builder]]: Builds the 1st half of the [[Vault Map]] so that your AI can navigate your notes.
- [[creation-builder]]: Builds the 2nd half of the [[Vault Map]] so that AI can create notes following your templates and standards.
- [[skill-builder]]: The playbook your AI uses to create skills in a consistent format (and register them in the [[Skill Map]]).
- [[structure-advisor]]: Proposal-only thinking partner for when new content doesn't fit your vault structure — proposes options, never builds them.
- ---
##### 🔱 [[Daily Trident System]]: Manage your day
- [[daily-brief]]: Pulls in reference points (recently modified notes, active projects, emails, weather, etc) into one shared working doc between you and AI.
- [[daily-log]]: Auto-scans Cowork sessions and Ideaverse file changes, writes timestamped entries to today's log.
- ---
##### 🏔️ [[Sherpa System]]: Map out a topic of interest
- [[sherpa]]: Asks you universal questions about a topic and then builds a starter MOC in your voice. 
- [[style-guide-MOC]]: A powerful reference guide for what a well-shaped MOC looks like. (Used by the sherpa skill.)
- ---
##### ♻️ [[Weekly Review System]]: Review your week 
- [[weekly-review]]: Weekly intake session — triages project list, captures new projects, collects next-week context, and writes the Weekly Note. Optionally runs meal-planner at the end.
- [[meal-planner]]: Brain dump → formatted Weekly Meal Plan note. Runs standalone or as part of the weekly review.
- ---
##### 💥 [[Rock Tumbler System]]: Get fast feedback on your work
- [[rock-tumbler]]: A thinking partner for any creative endeavor. Asks what kind of feedback you need, surfaces blind spots and tensions, never writes your final product. Built on the IDI framework and K. Anders Ericsson's fast-feedback principle.
- [[style-guide-writing-AI]]: AI trope blacklist — reference to avoid AI-flavored language in outputs.
- [[style-guide-writing-me]]:  the lightweight style guide version for LYAI students.
- ---
##### と [[Chronicler System]]: Save conversations
- [[verbatim]]: Save an AI conversation word-for-word to a note (often a new note, but works for existing notes too)
- [[summarizer]]: Summarize a conversation, meeting note, or transcript into a fixed structure (Summary, Takeaways, Topics, Next Steps, Transcript).
- [[quick-append]]: Quickly append a chunk of an AI conversation to a note (defaults to the daily note, unless given a different note).
- ---
##### 🧹 [[Janitor System]]: Maintain your notes & AI assistant
- [[cascade]]: Propagate a *name change* across body text, frontmatter, paths, and scheduled tasks. Skips history files.
- [[harmonize]]: Propagate a *convention change* across notes that have shared conventions (rules, formatting, headings, labels, structures).
- ---
- [[navigation-janitor]]: The other side of `navigation-builder`. Audits the first half of the Vault Map and ensures all text, notes, links, and instructions are in alignment.
- [[creation-janitor]]: The other side of `creation-builder`. Audits the second half of the Vault Map and ensures all text, notes, links, and instructions are in alignment.
- [[skills-janitor]]: Audits your skill files against the schema defined by skill-builder. Fixes drift.
##### 🚚 [[Courier System]]: Share notes between vaults & people 
- [[sanitize]]: Duplicate a note and produce a shareable version with personal details abbreviated, flagged, or removed.
- [[collator]]: Reads a note, finds every wiki-link in it, and appends summaries of each linked note—resulting in a self-contained file for sharing that makes sense to others who don't have access to the original vault. 
- [[courier]]: Duplicates a note from the user's Ideaverse to another ideaverse (e.g., a team vault) for sharing.
- ---
##### 📎 EXTRA: Skills without an assigned system yet
- [[project-intake]]: Takes a single idea or task list and files it properly — new/existing project note, background, backlog, and next actions pushed live to Things.
- ---

# Skills as Expanded List
This expanded list is maintained and utilized by AI to understand the triggers it needs to be aware of and the dependencies that some skills have. 


### 🦾 [[AI OS Autobuilder System]]: Build your AI Assistant

- [[me-builder]]:
	- **Description**: Builds the user's personalized me.md briefing file by scanning their existing notes for identity content (principles, values, recurring thinkers and concepts) and combining it with a short setup interview. Models the output on me (example) — installs Rules, Conventions, and Skills sections verbatim while the personal sections come from the user's own notes plus low-friction reactions to what AI surfaces. Run early in the LYAI journey to give the user's AI a working briefing, and re-run later as the vault grows. Identity content always comes from the user's own words; nothing fabricated.
	- **Triggers**: `build my me.md`, `set up my me.md`, `run me-builder`, `me builder`, `build my dossier`, `dossier builder`, `build a profile from my vault`, `who am I according to my vault`, `set up my AI briefing`, `refresh my me.md`
	- **Dependencies**: [[me (example)]]
	- **Path**: `/AIOS/Skills/me-builder`
- [[navigation-builder]]:
	- **Description**: Builds the Navigation half of the Vault Map (the "How to Navigate your Folder Structure" section). Scans the vault root + one level deep, drafts a folder tree with one-line annotations per folder, and edits the existing Vault Map.md in place. Pairs with creation-builder, which owns the Creation half. Run after me-builder, once the vault has a settled folder structure. Re-run when folders change meaningfully. Default scan depth is root + 1; deeper folders only on explicit user request. Does not touch the Creation tables, Cross-Ideaverse section, or Unsorted section.
	- **Triggers**: `build my vault map navigation`, `set up vault map navigation`, `run navigation-builder`, `navigation builder`, `map my folders`, `explain my folders to AI`, `refresh vault map navigation`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/navigation-builder`
- [[creation-builder]]:
	- **Description**: Builds the Creation half of the Vault Map (the "How to Create Notes Properly" section). Welcomes the user, verifies vault access, reuses an existing Vault Map rebuild sibling or creates one if none exists, then scans the templates folder (default `x/Templates/`) and drafts three tables — AIOS/History note types, common Ideaverse note types, and other available templates. Pairs with navigation-builder, which owns the Navigation half. Run after me-builder and (typically) navigation-builder. Installs the Special Note Creation Rules block verbatim (no tags, timestamped calendar files, etc.); the user can add custom rules on top. Does not touch the Navigation section, Cross-Ideaverse section, or Unsorted section.
	- **Triggers**: `build my vault map creation`, `set up vault map creation`, `run creation-builder`, `creation builder`, `map my templates`, `explain my templates to AI`, `refresh vault map creation`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/creation-builder`
- [[skill-builder]]:
	- **Description**: Creates a new single-file Markdown skill in /AIOS/Skills/, fills the required YAML frontmatter, and registers it in the Skill Map under the right system. On first run (when the Skill Map note does not yet exist), bootstraps the Skill Map from a starter scaffold before creating the requested skill. Use when the user wants to capture a repeatable workflow as a named skill in their Ideaverse.
	- **Triggers**: `make a skill`, `make me a skill`, `create a skill`, `new skill`, `draft a skill`, `skill for`, `let's make a skill`, `I want to capture this as a skill`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/skill-builder`
- [[structure-advisor]]:
	- **Description**: A proposal-only thinking partner for extending vault structure. Triggered when new content, a new kind of information, or a recurring need doesn't cleanly fit the folders, note types, or templates documented in the Vault Map. Reads the Vault Map plus the actual folders and templates it references, checks whether the content genuinely doesn't fit before assuming it doesn't, then proposes options for extending the structure — new note type and template, new folder, new frontmatter value, new Atlas support-note category, or similar — ordered lightest-touch first with trade-offs and sprawl risk noted. Never edits the Vault Map, never creates folders, templates, or notes. Output is a proposal in chat only; hands off to navigation-builder, creation-builder, or skill-builder if the user wants an approved proposal formalized.
	- **Triggers**: `this doesn't fit my vault`, `this doesn't fit anywhere`, `help me extend my vault structure`, `brainstorm vault structure`, `where should this go in my vault`, `I need a new section in my vault`, `structure advisor`, `new note type idea`, `extend my vault`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/structure-advisor`

### 🔱 [[Daily Trident System]]: Manage your day

- [[daily-brief]]:
	- **Description**: Daily working document. Markdown file in AIOS/History/. Pulls calendar, email, weather, active projects, and any connected task/project-management app. The user annotates with their own prefix bullets (e.g., initials) and {action markers}. Rolling 7-day context window. Scheduled daily in the user's timezone.
	- **Triggers**: `daily brief`, `run my daily brief`, `build my daily brief`, `generate today's brief`, `holistic briefing`, `give me a briefing`, `what's going on`, `strategic briefing`, `catch me up`
	- **Dependencies**: Google Calendar MCP, Gmail MCP, Weather API (plus any task/project-management MCP the user has connected)
	- **Path**: `/AIOS/Skills/daily-brief`
- [[daily-log]]:
	- **Description**: Automated interstitial daily log. Scans all Cowork sessions and file changes, then writes timestamped entries to today's daily log. Fully hands-off.
	- **Triggers**: `daily log`, `log this`, `journal this`, `interstitial journal`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/daily-log`

### 🏔️ [[Sherpa System]]: Map out a topic of interest

- [[sherpa]]:
	- **Description**: The Sherpa System skill. Asks the user several universal questions about a topic — what they know, what they don't, why now, who it's for, what's in/out of scope — then builds a Map of Content shaped to the user's voice and aims that gives them a confident starting map of the terrain. The user still does the climbing.
	- **Triggers**: `run the sherpa system`, `run sherpa`, `sherpa me`, `help me map this topic`, `build me an MOC for this topic`, `I want to learn X — sherpa it`
	- **Dependencies**: [[style-guide-MOC]]
	- **Path**: `/AIOS/Skills/sherpa`
- [[style-guide-MOC]]:
	- **Description**: Reference skill — describes what a well-shaped Map of Content looks like for this user. Invoke this whenever an MOC is being built (Sherpa System) or audited, so the output looks and feels like one of the user's own, not a generic outline.
	- **Triggers**: `show me the MOC style guide`, `what does a good MOC look like`, `how should this MOC look`, `check this MOC against the style guide`, `make this MOC feel like one of mine`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/style-guide-MOC`

### ♻️ [[Weekly Review System]]: Review your week

- [[weekly-review]]:
    - **Description**: Weekly intake session. Prompts Alex to pull up her project list, then asks three questions one at a time — status changes & closures, new projects to create, next week context (WFH days, events, plans). Proposes all vault changes before acting, then writes the Weekly Note for the coming week. Offers to run meal-planner at the end. Output is what the daily brief reads all week.
    - **Triggers**: `run the weekly review system`, `run weekly review`, `review my week`, `help me review my week`, `preview my week`
    - **Dependencies**: [[Template - Weekly Note]], [[meal-planner]]
    - **Path**: `/AIOS/Skills/weekly-review`
- [[meal-planner]]:
    - **Description**: Walks Alex through the week's meals via brain dump, then formats the output into the Weekly Meal Plan note. Runs standalone or as an optional module at the end of the weekly review. If called from within weekly review, week context (WFH days, events) is already known — uses it without re-asking.
    - **Triggers**: `meal planning`, `plan meals`, `plan my meals`, `fill out the meal plan`, `what are we eating this week`, `meal plan for the week`, `run meal planner`
    - **Dependencies**: [[Template - Weekly Meal Plan]]
    - **Path**: `/AIOS/Skills/meal-planner`

### 💥 [[Rock Tumbler System]]: Get fast feedback on your work

- [[rock-tumbler]]:
	- **Description**: The core Rock Tumbler skill. A posture skill — turns AI into a thinking partner for any creative endeavor where feedback is wanted: essays, ideas, course designs, systems, writing, strategies. Built on Steve Jobs' rock tumbler metaphor and K. Anders Ericsson's fast-feedback principle. Hardcoded opening behavior: AI always asks what kind of tumbling is needed before responding. Governs by the IDI framework (Imagine, Discern, Integrate). AI surfaces blind spots, tensions, and alternatives — never writes the final product unless explicitly asked, and even then labels it as a reference point to react to. User is always in the driver's seat.
	- **Triggers**: `rock tumbler`, `rock tumblr`, `tumble this`, `run the rock tumbler`, `get my rocks tumbling`, `I'm stuck on this`, `give me feedback on this`, `what am I missing`, `blind spot check`, `thinking partner`, `sounding board`, `I need a second opinion`, `what do you think about this`, `feedback on my idea`, `help me think through this`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/rock-tumbler`

- [[style-guide-writing-AI]]:
	- **Description**: AI trope blacklist — reference to avoid AI-flavored language in outputs. Catalogs the most common AI writing tells (negative parallelism, em-dash addiction, bold-first bullets, "delve" and friends, false ranges, the dramatic "The X? A Y." pattern, etc.) so the user's AI doesn't produce slop. Use whenever the user asks you to write or edit text meant for an audience — apply alongside any positive style guide.
	- **Triggers**: `style guide`, `copy edit`, `proofread`, `clean up this draft`, `edit for style`, `review this email`, `review this copy`, `writing rules`, `check my writing`, `polish this`, `AI tropes`, `avoid AI language`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/style-guide-writing-AI`
- [[style-guide-writing-me]]:
	- **Description**: A starter writing style guide for the user's own published content—emails, newsletters, blog posts, landing pages, public-facing copy. Covers universal good-writing principles plus a section for the user to record their own preferences as they develop them. Use whenever the user asks you to write, edit, proofread, or review text meant for an audience.
	- **Triggers**: `style guide`, `copy edit`, `proofread`, `clean up this draft`, `edit for style`, `review this email`, `review this copy`, `writing rules`, `check my writing`, `polish this`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/style-guide-writing-me`

### と [[Chronicler System]]: Save conversations

- [[verbatim]]:
	- **Description**: Save a conversation (or specified scope of it) to a new note in `AIOS/History/`, with the original exchange preserved word-for-word at the bottom under a `# Transcript` header. Triggered by any phrase containing the word "verbatim." Critical — no summarizing, no edits, no exceptions to the transcript content.
	- **Triggers**: `save verbatim`, `save this verbatim`, `verbatim to a new note`, `save this verbatim to a new note`, `capture verbatim`, `transcript verbatim`, `keep this verbatim`, `drop this verbatim`, `verbatim`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/verbatim`
- [[summarizer]]:
	- **Description**: Summarize a conversation, meeting note, or transcript into a fixed four-part structure — BLUF, Key Takeaways & Headlines, Topics & Things, Next Steps — with the verbatim transcript preserved underneath. Use when the user says "summarize this," "apply the summarizer," "summarize this meeting," or asks for a BLUF-style readout. Pairs with the verbatim skill — summarizer adds structured synthesis on top of an unedited transcript, never in place of it.
	- **Triggers**: `summarize this`, `summarize the conversation`, `run the summarizer`, `apply the summarizer`, `summarize this meeting`, `summarize this transcript`, `summarizer`, `summary with takeaways`, `BLUF this`, `give me a BLUF`
	- **Dependencies**: [[verbatim]]
	- **Path**: `/AIOS/Skills/summarizer`
- [[quick-append]]:
	- **Description**: Quickly append a chunk of an AI conversation (or any text the user passes) to a note. Defaults to today's daily note in `Calendar/Days/`. Frictionless — no reading, no analyzing, no rewriting. Just appends with a small timestamp marker so the user can capture a thought mid-flow without leaving Cowork. Use whenever the user wants to drop something into their daily note (or another note) without breaking out of their current task.
	- **Triggers**: `quick append`, `quick-append`, `append this`, `append this to my daily note`, `add this to my daily note`, `drop this in my daily note`, `capture this to my daily note`, `jot this down`, `add to today`, `quick add`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/quick-append`

### 🧹 [[Janitor System]]: Maintain your notes & AI Assistant

- [[cascade]]:
	- **Description**: Propagate a name change throughout the Ideaverse after a file rename. Searches wiki-links in body text, YAML frontmatter values (`up`, `related`, `dependencies`, `name`, `system`, `collections`), path strings, and scheduled task prompts in Cowork. Distinguishes references that should update from references intentionally left alone (Obsidian's `workspace.json`, dated history files). Always reports findings and waits for approval before editing.
	- **Triggers**: `cascade`, `cascade this rename`, `I renamed X cascade it`, `update all references to`, `propagate this rename`, `percolate this`
	- **Dependencies**: Cowork scheduled-tasks MCP (for task prompts)
	- **Path**: `/AIOS/Skills/cascade`
- [[harmonize]]:
	- **Description**: Propagate a convention or pattern change across a family of related skills or notes — and to whichever meta-skill specifies the pattern. Use after editing a convention in one or two skills (heading name, label format, section ordering, frontmatter shape) to find and update siblings in the same system, plus the spec note (e.g. skill-builder) that documents the pattern. Distinct from cascade, which propagates filename renames; harmonize propagates internal shape. Always shows diffs before editing and waits for approval.
	- **Triggers**: `harmonize`, `harmonize this change`, `harmonize the family`, `align the family`, `align skill-builder`, `make the family match`, `propagate this pattern`, `sync this convention`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/harmonize`
- [[navigation-janitor]]:
	- **Description**: Audits the Navigation half of the Vault Map (the "# How to Navigate your Folder Structure" section) against the actual vault folder structure. Catches drift in three directions — folder-side (real folders not documented in Navigation), registration-side (Navigation rows pointing at folders that no longer exist), and convention drift (read-only / inbox flags that don't match reality, framework drift). Reports first, fixes safe drift on approval, surfaces judgment calls. Run after folder reorganization or as periodic hygiene.
	- **Triggers**: `navigation janitor`, `audit navigation`, `check vault map navigation`, `vault map navigation drift`, `folder drift`, `are my folders in sync`, `update the vault map navigation`, `what folders are missing from the vault map`, `clean up the vault map navigation`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/navigation-janitor`
- [[creation-janitor]]:
	- **Description**: Audits the Creation half of the Vault Map (the "# How to Create Notes Properly" section) against the actual templates folder. Catches drift in three directions — template-side (real templates not in any table), registration-side (table rows referencing template files that don't exist), and convention drift (Special Note Creation Rules altered, "always read the template file" principle missing). Reports first, fixes safe drift on approval, surfaces judgment calls. Run after templates folder changes or as periodic hygiene.
	- **Triggers**: `creation janitor`, `audit templates`, `check vault map creation`, `templates drift`, `are my templates in sync`, `update the vault map creation`, `what templates are missing from the vault map`, `clean up the vault map creation`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/creation-janitor`
- [[skills-janitor]]:
	- **Description**: Audits the skill files in /AIOS/Skills/ against the Skill Map and against the schema defined by skill-builder. Catches drift in three directions — file-side (frontmatter wrong, name field doesn't match filename, phantom links), registration-side (skill not in the Skill Map's two H1 sections, path string stale, retired skill still listed), and orphan-side (Skill Map links pointing at deleted skill files). Reports first, fixes on approval, never auto-edits frontmatter without surfacing.
	- **Triggers**: `janitor`, `skills janitor`, `audit skills`, `check skills`, `are my skills in sync`, `skill health check`, `update the skill map`, `what skills are missing from the map`, `reconcile skills`, `skill drift`, `clean up the skills`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/skills-janitor`

### 🚚 [[Courier System]]: Share notes between vaults & people

- [[sanitize]]:
	- **Description**: Duplicate a note and produce a shareable version with personal details abbreviated, flagged, or removed. Full names get auto-shortened to first name + last initial. Personal references (family, friends, journals, memories, experiences) get flagged for the user's judgment. Never modifies the source — always works on a duplicate. Use when preparing a note for a paid product, course, blog post, or any external audience.
	- **Triggers**: `sanitize this`, `sanitize this note`, `sanitize this for sharing`, `sanitize for LYAI`, `make a shareable version`, `prep this for sharing`, `scrub this for sharing`, `redact personal details`, `clean this for public`, `share-safe version`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/sanitize`
- [[collator]]:
	- **Description**: Reads a note, finds every wiki-link in it, locates and reads each linked file, and appends a rich "Insights from Each Linked Note" section that summarizes each linked note — with emphasis on what's pertinent given the rest of the note's content. The result is a self-contained file that makes sense without access to the original vault. Use this skill whenever Nick says "collate," "expand the links," "make this standalone," "add context for the links," "summarize the linked notes," "full context," or any variation of wanting a note's links resolved into inline summaries. Also trigger when Nick is preparing a note to share outside his Ideaverse and the note has wiki-links that won't resolve for the recipient.
	- **Triggers**: `collate this note`, `collate the links`, `expand the links`, `summarize the linked notes`, `make this note standalone`, `add context for all links`, `full context`, `compile linked notes`, `resolve links`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/collator`
- [[courier]]:
	- **Description**: Duplicates a note from Nick's Ideaverse to another ideaverse (like LYT Station) for sharing with team members. Handles path resolution, confirms the destination exists, and preserves the file intact. Use this skill whenever Nick says "send this to," "share this with the team," "copy this to LYT Station," "duplicate to," "put this in," "courier this," or any variation of moving a file from his Ideaverse to another location — especially when the destination is another vault or team folder. When Nick asks to share with "full context," run collator first, then courier the enriched file.
	- **Triggers**: `send this to`, `share this with`, `copy this to`, `duplicate to`, `move to LYT Station`, `send to the team`, `share with the team`, `courier this`, `put this in LYT Station`, `move to Team folder`, `share this with full context`, `collate and send`, `collate and share`, `send this with context`, `share with the team with full context`, `full context share`, `collate and courier`
	- **Dependencies**: —
	- **Path**: `/AIOS/Skills/courier`

### 📎 EXTRA: Skills without an assigned system yet

- [[project-intake]]:
	- **Description**: Takes a single idea, task, or project thought and files it properly into the system — decides new vs. existing project note vs. standalone Things to-do, fills in background, splits backlog vs. next actions, pushes next actions live to Things (title, GTD context, when) via MCP, personal side only. Always confirms the plan before writing or pushing. Doesn't prioritize (that's weekly-review's job).
	- **Triggers**: `create a new project`, `I want to create a new project`, `I have some ideas I want to put into the system`, `I have a bunch of tasks I want to input into the system`, `help me file this into the system`, `process this brain dump`
	- **Dependencies**: Things MCP
	- **Path**: `/AIOS/Skills/project-intake`

---

When skills are combined with specific directions, we can create "roles" for AI, often called "agents."

A question to ask yourself when working with AI is, "Who needs to do this?"


---

# End of Skill Map

Go to [[Vault Map]].