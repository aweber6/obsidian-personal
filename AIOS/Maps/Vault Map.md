---
up:
  - "[[me]]"
related:
  - "[[Vault Map]]"
  - "[[Skill Map]]"
created: 2026-01-01
collections:
---
This is your AI's manual to navigate & work in your ideaverse.

> [!computer] [[me|me.md]] | **[[Vault Map]]** | [[Skill Map]] 

- [[me|me.md]] – `/me.md` – AI's briefing on who you are and how to interact with you.
- [[Vault Map]] – `/AIOS/Maps/Vault Map` – AI's manual to navigate & work in your ideaverse.
- [[Skill Map]] – `/AIOS/Maps/Skill Map` – All the defined skills AI can utilize on your behalf. 

- ---
- AI-specific core notes
	- [[CLAUDE]]: This file is specific to using Claude and must be at the root level.

# How to Navigate your Folder Structure

*Framework: Custom ACE-inspired — `Atlas` (reference & support material), `Calendar` (time-anchored notes), `Execution` (primary content: Areas, Efforts, Projects), `x` (vault support), `AIOS` (AI Operating System). No inbox folder — `Calendar/Daily-Notes/` is the capture layer, processed via `Home.md`.*

## Brief Overview

The fast-scan view. Read this first to orient.

- `AIOS/` — The AI Operating System: History, Maps, Skills, Systems.
- `Atlas/` — Reference and support material that informs Execution — not itself executable.
- `Calendar/` — Time-anchored notes. Currently one type: Daily Notes.
- `Execution/` — Primary content layer. Organized into Areas, Efforts, and Projects under conceptual Domains.
- `x/` — Vault support material: templates, reference, images, vault docs.
- `Home.md` — Vault entry point. Shows today's Daily Brief link, Active Projects, Waiting-For Projects, Unprocessed Daily Notes, Trips, Visits, and Appointments.

## Expanded Overview

The reference view. Use this when you need to know which subfolder a note belongs in.

- `AIOS/`
	- `History/` — Where AI writes timestamped notes (daily logs, briefs, transcripts, summaries). Currently empty. **AI-first: safe to write here freely.**
	- `Maps/` — The Vault Map and Skill Map live here.
	- `Skills/` — One markdown file per skill. AI reads these to know what it can do.
	- `Systems/` — Named workflows that group skills together (Daily Trident, Sherpa, Chronicler, etc.).
- `Atlas/` — Reference and support material. Everything here is surfaced via Dataview on map notes in Execution — it doesn't stand alone.
	- `Support Notes - Area/` — Reference notes scoped to a specific Area. Surfaced via Dataview on the relevant Area map note. (`type: area-support`)
	- `Support Notes - Effort/` — Reference notes scoped to a specific Effort. Surfaced via Dataview on the relevant Effort map note. (`type: effort-support`)
	- `Support Notes - Project/` — Reference notes scoped to a specific Project. Surfaced via Dataview on the relevant Project note. (`type: project-support`)
	- `Reference Notes - Trip/` — Trip reference notes, one per trip. Surfaced on the Travel area map. (`type: trip-reference`)
	- `Reference Notes - Visit/` — Visit reference notes, one per visit. Surfaced on the Visits area map. (`type: visit-reference`)
	- `Reference Notes - Doctor Appointments/` — Doctor appointment notes. Surfaced on Home.md and relevant area maps (e.g. TTC). (`type: doctor-appointment`)
- `Calendar/`
	- `Daily-Notes/` — Daily notes. Filename format `YYYY-MM-DD.md`. The capture layer — free-form, no structure required. Processed and retired once content is filed; `processed` frontmatter flag tracks status. **Human-first: AI reads but does not write here.**
	- `Weekly-Notes/` — Weekly notes. Two types: Weekly Note (`type: weekly-note`, review + schedule context) and Weekly Meal Plan (`type: weekly-meal-plan`). Filename format `Week of YYYY-MM-DD.md` and `Week of YYYY-MM-DD Meal Plan.md`. Updated by the user on their own cadence; read by the daily brief and weekly review skills.
- `Execution/` — The primary content layer. Three real folders; Domains are conceptual groupings only (no folders, no notes — they live as labels on `Home.md`).
	- `Areas/` — Area map notes. One per major life or work area (`type: area-map`). Each belongs to a Domain via the `domain` frontmatter property.
	- `Efforts/` — Effort map notes. Optional intermediate layer for sustained bodies of work spanning multiple Projects (`type: effort-map`). Links up to an Area.
	- `Projects/` — Project notes. Leaf node. Naming convention: `(nickname) Full Project Title`. (`type: project` or `type: knitting-project`)
- `x/` — Vault support material. Nothing here is primary content.
	- `Reference/` — Vault conventions and formatting standards (callout syntax, link type shorthand).
	- `Templates/` — All Templater templates. One file per note type. **Always read the template file before creating a note.**
	- `VaultDocs/` — Documents about the vault itself: spec, audit reports, AI-generated vault-level docs.
	- `images/` — Image assets referenced by notes throughout the vault.

## Conventions

- **`Calendar/Daily-Notes/` is human-first.** The capture layer. AI reads daily notes but does not write into them unless explicitly invited.
- **`AIOS/History/` is AI-first.** Safe for AI to write timestamped notes freely. No human writes here.
- **`Atlas/` is not an inbox or Execution layer.** Notes here are reference or support material. They never stand alone — they're always surfaced via Dataview on a map note in Execution. Creating a note directly in Atlas without linking it to a parent Execution note would leave it orphaned.
- **Domains are not folders.** The Domains layer (career, finance, health, hobbies, home, personal systems, relationships, travel & visits) exists only as label groupings on `Home.md`. Do not create domain-level folders or notes.
- **Project naming gotcha.** Projects use `(nickname) Full Project Title` format. The parenthetical nickname is extracted by Templater and used to auto-generate `folder-name`. Don't drop the parenthetical.
- **No `+/` inbox folder exists.** The original Vault Map references a `+/` folder that does not exist in this vault. Daily notes are the capture layer.
- **Dotfolders (`.obsidian/`, `.trash/`, `.git/`) are out of scope.** Never edit, never enumerate.

# How to Create Notes Properly

## Note Creation

- **Templates are required.** Every new note starts from a template in `x/Templates/`. Never create notes from scratch.
- **Always read the template file before instantiating it.** Read the actual `.md` file — don't reconstruct frontmatter from memory. Templates change; the file is the source of truth.
- **All templates auto-move on creation.** Every template in this vault uses Templater's `tp.file.move()` to place the note in the correct folder automatically. Don't manually file a note created from a template — it will land where it belongs.
- **Frontmatter rules:** `type` is pre-filled by the template — don't change it. Fill in `domain` (Area maps), `area` (Efforts, Projects, Support notes), `effort` (Projects, if applicable), `status` (Efforts and Projects), and any `date` fields not auto-filled by Templater. Leave optional fields blank rather than guessing.
- **Project naming gotcha:** Project and Knitting Project templates extract the nickname from the title's leading parenthetical — `(nickname) Full Title`. Don't drop the parenthetical; Templater uses it to auto-generate `nickname` and `folder-name` frontmatter.
- ---
- **NEVER add tags.** This vault doesn't use them. Links and frontmatter do the work tags would do elsewhere.
- **Include the user's verbatim transcript in notes.** Short notes: near the top. Long notes: under a `# Transcript` header at the bottom. Never summarize in place of the transcript.
- **Calendar files must have timestamped filenames** (e.g., `2026-03-05 Meeting Name.md`). Daily notes: `YYYY-MM-DD.md`.
- **Always `ls` the full directory tree before placing a file** — check for subfolders so a new note doesn't land in the wrong layer.

## AIOS/History Note Types

Timestamped notes that AI writes on the user's behalf. All land in `AIOS/History/`.

*No dedicated templates exist for these note types yet. AI should create them as plain markdown files (no template) following the naming conventions below.*

| Note Type | Template | Syntax |
| --- | --- | --- |
| Daily Log | *(none — plain markdown)* | `YYYY-MM-DD Daily Log.md` |
| Daily Brief | *(none — plain markdown)* | `YYYY-MM-DD Daily Brief.md` |
| Conversation (verbatim) | *(none — plain markdown)* | `YYYY-MM-DD Verbatim - <topic>.md` |
| Conversation (summary) | *(none — plain markdown)* | `YYYY-MM-DD Summary - <topic>.md` |

## Ideaverse Note Types

The user's everyday note types. One template per type; one row per location.

| Note Type | Template | Location |
| --- | --- | --- |
| Daily Note | `Template - Daily Note.md` | `Calendar/Daily-Notes/` |
| Weekly Note | `Template - Weekly Note.md` | `Calendar/Weekly-Notes/` |
| Weekly Meal Plan | `Template - Weekly Meal Plan.md` | `Calendar/Weekly-Notes/` |
| Area Map | `Template - Area Note.md` | `Execution/Areas/` |
| Effort Map | `Template - Effort Note.md` | `Execution/Efforts/` |
| Project | `Template - Project Note.md` | `Execution/Projects/` |
| Knitting Project | `Template - Knitting Project Note.md` | `Execution/Projects/` |
| Area Support | `Template - Area Support.md` | `Atlas/Support Notes - Area/` |
| Effort Support | `Template - Effort Support.md` | `Atlas/Support Notes - Effort/` |
| Project Support | `Template - Project Support.md` | `Atlas/Support Notes - Project/` |
| Trip Reference | `Template - Trip.md` | `Atlas/Reference Notes - Trip/` |
| Visit Reference | `Template - Visit.md` | `Atlas/Reference Notes - Visit/` |
| Doctor Appointment | `Template - Doctor Appointment.md` | `Atlas/Reference Notes - Doctor Appointments/` |

## In-note Views (Embeddable Snippets)

*No embeddable snippet templates found in `x/Templates/`. Add rows here if any are created.*

## Other Templates Available

*All templates are accounted for in the tables above — no catch-all entries.*

---

End of Vault Map.

> [!important] **Behavioral rules live in `me.md`** — DO NOT REWRITE USER, no phantom links, ask before external actions, drop AI tropes, janitorial links only. Read both files before acting.

Go to [[Skill Map]].
