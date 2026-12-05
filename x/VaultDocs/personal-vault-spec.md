# PersonalVault Specification

> Living document. Update this spec first, then propagate changes to notes and templates.

---

## Top-Level Structure

```
PersonalVault/
├── Atlas/
├── Calendar/
├── Execution/
├── x/
└── Home.md
```

### Folder Roles

| Folder | Role |
|--------|------|
| `Atlas/` | Reference and support material that informs Execution — not itself executable |
| `Calendar/` | Time-anchored notes — currently Daily Notes only |
| `Execution/` | Primary content layer — organized into Domains, Areas, Efforts, and Projects |
| `x/` | Reference, templates, and vault support material — not primary content |
| `Home.md` | Entry point to the vault (top-level, not inside any folder) |

---

## x

The `x/` folder holds vault support material — not primary content. Nothing in `x/` is part of the Execution hierarchy.

### Subfolders

| Subfolder | Role |
|-----------|------|
| `x/images/` | Images referenced anywhere in the vault. Kept here to avoid loose files. |
| `x/Reference/` | Reference material for vault conventions — callout examples, link type shorthand, formatting standards. |
| `x/Templates/` | All Templater templates. One template per note type. |
| `x/VaultDocs/` | Documents about the vault itself — the spec, audit reports, and any AI-generated vault-level documents. |

---

## Atlas

The Atlas folder holds reference and support material that informs Execution but is not itself executable.

### Subfolders

| Subfolder | Role |
|-----------|------|
| `Atlas/Support Notes - Area/` | Reference notes scoped to a specific Area. Surfaced via Dataview on the relevant Area map note. |
| `Atlas/Support Notes - Effort/` | Reference notes scoped to a specific Effort. Surfaced via Dataview on the relevant Effort map note. |
| `Atlas/Support Notes - Project/` | Reference notes scoped to a specific Project. Surfaced via Dataview on the relevant Project note. |
| `Atlas/Reference Notes - Trip/` | Reference notes for trips. Surfaced via Dataview on the Travel area map note. |
| `Atlas/Reference Notes - Visit/` | Reference notes for visits. Surfaced via Dataview on the Visits area map note. |
| `Atlas/Reference Notes - Doctor Appointments/` | Reference notes for doctor appointments. Surfaced via Dataview on Home.md and the Medical/TTC area maps. |

---

## Execution

### Conceptual Hierarchy

There are four levels of organization in Execution. Three of these map to actual folders; one exists only as a conceptual grouping.

| Level | Folder | Description |
|-------|--------|-------------|
| Domain | *(none)* | Highest-level grouping. Labels only — no folder, no map note. Lives on the Home note. |
| Area | `Execution/Areas/` | Major life or work area. One map note per area. |
| Effort | `Execution/Efforts/` | Optional intermediate layer for sustained bodies of work spanning multiple projects. |
| Project | `Execution/Projects/` | Leaf node. A discrete piece of work with a defined outcome. |

### Current Domains

| Domain | Areas |
|--------|-------|
| `career` | Career |
| `finance` | Budgeting, Purchases, Taxes |
| `health` | Fitness, Medical, TTC |
| `hobbies` | Cooking, Knitting, Photography |
| `home` | Home Decor, Home Maintenance |
| `personal systems` | AI Exploration, Personal Workflows, Productivity Stack |
| `relationships` | Friends & Family, Lou |
| `travel & visits` | Travel, Visits |

### Principles

- Domains are not folders. They are grouping labels used on the Home note to organize Area links. No domain-level note exists.
- Every Project belongs to an Area. The Effort layer is optional.
- Structure should reflect actual content — avoid creating Areas, Efforts, or Projects just to fill out the hierarchy.

---

## Calendar

The Calendar folder holds time-anchored notes. Currently contains one note type: Daily Notes.

Daily Notes serve as the primary capture layer — a frictionless place to write anything down without needing to decide where it belongs. They are not permanent reference material; they are a processing queue. Once a daily note has been reviewed and its contents filed into the correct locations in the vault, it is marked as processed and effectively retired.

The Home note contains a Dataview table showing all unprocessed daily notes (where `processed = false`), serving as the processing inbox.

---

## Home.md

The Home note is the vault entry point. It has three sections: an unnamed top section for Execution status, a Calendar section for upcoming time-anchored items, and an Atlas section for navigating to Areas.

**Top section (no header)**
- **Active Projects** — Dataview table of all projects with `status = "active"`
- **Projects Waiting-For** — Dataview table of all projects with `status = "waiting-for"`
- **Project Lists** — link to a separate note containing Dataview callouts for all project statuses (active, waiting-for, on-hold, someday, complete). Used during planning and weekly reviews. Home.md shows only active and waiting-for to avoid clutter.
- **Unprocessed Daily Notes** — Dataview table of daily notes where `processed = false`, sorted by date ascending

**Calendar section**
- **Year at a glance** — link to external Google Sheets calendar
- **Trips** — Dataview table of upcoming trip references, sorted by start date
- **Visits** — Dataview table of upcoming visit references, sorted by start date
- **Appointments** — Dataview table of upcoming doctor appointments, sorted by date

**Atlas section**

One callout per domain. Each contains a Dataview table pulling all area maps where `domain` matches that domain's label. Current domains are listed in the Execution section above.

---

## Note Types & Templates

Each note type below corresponds to a Templater template stored in the vault. Templates are the canonical source — this section describes the expected structure so it can be audited against the vault.

---

### Daily Note

**Location:** `Calendar/Daily-Notes/`  
**Template:** `x/Templates/Template - Daily Note.md`  
**Creation:** Triggered via Obsidian's Daily Notes core plugin (calendar button in sidebar). Plugin handles placement into `Calendar/Daily-Notes/` directly — no `tp.file.move()` in the template.

| Property | Type | Description |
|----------|------|-------------|
| `type` | string | Always `daily-note` |
| `processed` | checkbox | `false` on creation. Manually checked once all content has been reviewed and filed into the correct vault locations. |
| `date` | date | Auto-populated on creation (`YYYY-MM-DD`) |

No required body structure. Free-form capture — anything worth writing down goes here without needing to decide where it belongs. Content is later processed and filed; the note itself is retained but not actively used after processing.

---

### Area Map

**Location:** `Execution/Areas/`  
**Template:** `x/Templates/Template - Area Note.md`

| Property | Type | Description |
|----------|------|-------------|
| `type` | string | Always `area-map` |
| `domain` | string | Free-form plain text. Which domain this area belongs to. Not a note link. |

Body contains three open Dataview callouts: one pulling linked area support notes from `Atlas/Support Notes - Area/`, one pulling child efforts from `Execution/Efforts/`, and one pulling child projects from `Execution/Projects/`. All query by matching `area` property to this note's link using `contains(area, this.file.link)` to handle both scalar and list-format property values.

**Area-specific extensions:**

The Travel and Visits area maps extend the base template with additional Dataview callouts for their respective reference note types. Each adds two extra callouts — one for upcoming and one for completed — querying their Atlas reference folder by `trip-status` or `visit-status` respectively.

---

### Area Support

**Location:** `Atlas/Support Notes - Area/`  
**Template:** `x/Templates/Template - Area Support.md`

| Property | Type | Description |
|----------|------|-------------|
| `type` | string | Always `area-support` |
| `area` | link | Wiki-link to the parent Area map note |

No required body structure. Free-form reference or supporting content for the parent area.

---

### Effort Map

**Location:** `Execution/Efforts/`  
**Template:** `x/Templates/Template - Effort Note.md`

| Property | Type | Description |
|----------|------|-------------|
| `type` | string | Always `effort-map` |
| `area` | link | Wiki-link to the parent Area map note |
| `status` | string | Conventional values: `active`, `waiting-for`, `on-hold`, `someday`, `complete` |

Body contains two open Dataview callouts: one pulling linked effort support notes from `Atlas/Support Notes - Effort/`, and one pulling child projects from `Execution/Projects/`. Both query by matching `effort` property to this note's link.

---

### Effort Support

**Location:** `Atlas/Support Notes - Effort/`  
**Template:** `x/Templates/Template - Effort Support.md`

| Property | Type | Description |
|----------|------|-------------|
| `type` | string | Always `effort-support` |
| `effort` | link | Wiki-link to the parent Effort map note |

No required body structure. Free-form reference or supporting content for the parent effort.

---

### Project Note

**Location:** `Execution/Projects/`  
**Template:** `x/Templates/Template - Project Note.md`

**Naming convention:** `(nickname) Full Project Title` — nickname in parentheses at the start, extracted automatically by Templater.

| Property | Type | Description |
|----------|------|-------------|
| `type` | string | Always `project` |
| `nickname` | string | Auto-extracted from title parenthetical |
| `folder-name` | string | Auto-generated as `nickname_YYMM` (spaces replaced with underscores). Intended as the name for any filesystem folder used to store project assets outside the vault. |
| `status` | string | Conventional values: `active`, `waiting-for`, `on-hold`, `someday`, `complete` |
| `start-date` | date | Auto-populated on creation (`YYYY-MM-DD`) |
| `end-date` | date | Manually filled on completion |
| `area` | link | Wiki-link to parent Area map note |
| `effort` | link | Wiki-link to parent Effort map note (optional) |

Body contains five sections:

- **Context** — brief summary of what the project is and why it matters. Can be AI-generated from a brain dump or left blank.
- **Outputs** — links to final deliverables or key artifacts (documents, receipts, PDFs). Prioritizes what you'd most need when returning to a completed project.
- **Quick Start** — lightweight task backlog and re-entry checklist. Captures where you left off and what to activate into Things3 when returning to a paused project.
- **Environment** — where the work lives: URLs, boards, physical locations, tools in use. Spatial context for fast re-entry.
- **Support Notes** — Dataview table pulling all project support notes from `Atlas/Support Notes - Project/` where `project` matches this note's link.

This is the default project type. Specialized project types share the same frontmatter properties but use a different body structure suited to their domain. See below for currently supported specialized types.

---

### Knitting Project Note

**Location:** `Execution/Projects/`  
**Template:** `x/Templates/Template - Knitting Project Note.md`

**Naming convention:** Same as standard project — `(nickname) Full Project Title`.

Frontmatter properties are identical to the standard Project Note, with one exception: `area` is hardcoded to `[[Knitting]]` in the template and should always point to the Knitting area map.

Body contains six sections suited to tracking a knitting project:

- **Pattern** — stitch counts, shaping notes, and pattern-specific instructions
- **Yarn** — yarn used, colorways, yardage
- **Needle Size(s)** — needle size(s) required
- **Gauge** — pattern gauge and actual gauge achieved
- **Techniques** — links or notes on specific techniques used
- **Notes** — free-form

---

### Project Support

**Location:** `Atlas/Support Notes - Project/`  
**Template:** `x/Templates/Template - Project Support.md`

| Property | Type | Description |
|----------|------|-------------|
| `type` | string | Always `project-support` |
| `project` | link | Wiki-link to the parent Project note |

No required body structure. Free-form reference, working notes, or extended analysis for the parent project.

---

### Trip Reference

**Location:** `Atlas/Reference Notes - Trip/`  
**Template:** `x/Templates/Template - Trip.md`

| Property | Type | Description |
|----------|------|-------------|
| `type` | string | Always `trip-reference` |
| `trip-status` | string | Conventional values: `upcoming`, `complete` |
| `destination` | string | Primary destination of the trip |
| `date-start` | date | Trip start date |
| `date-end` | date | Trip end date |
| `travel-companions` | string | Who is traveling |

Body contains comprehensive sections for capturing trip logistics. Checklists are intentionally comprehensive — remove inapplicable items per trip:

- **Flights** — departure and return flight details (airline, airport, times, flight number, confirmation number, baggage allowance, email confirmation link)
- **Accommodation** — hotel name, address, check-in/out dates, confirmation number, email confirmation link
- **Itinerary** — day-by-day table with plan and notes columns
- **Places to Visit** — free-form list of destinations or activities
- **Packing List** — comprehensive checklist, prune per trip as needed
- **Before Travel Checklists** — night-before and day-of task checklists
- **Notes** — free-form

Surfaced on the Travel area map via a Dataview query split by `trip-status` — upcoming trips and completed trips shown separately.

---

### Visit Reference

**Location:** `Atlas/Reference Notes - Visit/`  
**Template:** `x/Templates/Template - Visit.md`

| Property | Type | Description |
|----------|------|-------------|
| `type` | string | Always `visit-reference` |
| `visit-status` | string | Conventional values: `upcoming`, `complete` |
| `destination` | string | Context for the visit (e.g. city visitors are coming from) |
| `date-start` | date | Visit start date |
| `date-end` | date | Visit end date |
| `visitors` | string | Who is visiting |

Body contains sections for hosting logistics. Checklists are intentionally comprehensive — remove inapplicable items per visit:

- **Flights** — visitor arrival and departure flight details (airline, airport, date, times, flight number)
- **Itinerary** — day-by-day table with plan and notes columns
- **Places to Visit** — free-form list of planned activities or destinations
- **Before Visitors Checklists** — preparation tasks checklist
- **Notes** — free-form

Surfaced on the Visits area map via a Dataview query split by `visit-status` — upcoming and completed visits shown separately.

---

### Doctor Appointment

**Location:** `Atlas/Reference Notes - Doctor Appointments/`  
**Template:** `x/Templates/Template - Doctor Appointment.md`

| Property | Type | Description |
|----------|------|-------------|
| `type` | string | Always `doctor-appointment` |
| `date` | datetime | Appointment date and time |
| `provider` | string | Name of the provider or practice |
| `location` | link or string | Wiki-link to a location note (e.g. `[[CPMC Mission Bernal Campus]]`), or plain text for virtual/unnamed locations (e.g. `virtual`) |
| `appointment-type` | string | Kind of visit (e.g. `appointment`, `surgery`) |
| `care-area` | string | Plain-text grouping for the area of care this appointment belongs to (e.g. `TTC`, `general`). Not a link. Used to filter appointments on specific area maps. |
| `status` | string | Conventional values: `upcoming`, `complete` |

Body contains three sections:

- **Questions** — questions to ask at the appointment
- **Notes** — notes taken during or after the appointment
- **Reference Materials** — links to relevant documents, records, or prior notes

Surfaced on area maps via Dataview. The Medical area map shows all appointments (`WHERE type = "doctor-appointment"`). Area maps for specific care contexts (e.g. TTC) filter by `care-area` (`WHERE type = "doctor-appointment" AND care-area = "TTC"`).

---
