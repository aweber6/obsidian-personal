# PersonalVault Audit Report

**Date:** 2026-06-11  
**Auditor:** Read-only analysis against `personal-vault-spec.md`  
**Scope:** All notes and templates in the vault

---

## Summary

| Audit Category | Result |
|---|---|
| Frontmatter Compliance | ❌ Fail — multiple notes with wrong types, missing required properties, or undefined properties |
| File Location Compliance | ❌ Fail — two undefined subfolders in active use; daily notes in wrong subfolder |
| Dataview Query Compliance | ❌ Fail — systemic `effort`/`effort-map` mismatch; multiple wrong `FROM` paths; two status value mismatches |
| Template Compliance | ⚠️ Partial — stale comments in three templates; effort type mismatch in Area template |
| Structural Completeness | ✅ Pass — all spec-required folders exist; all area maps have `domain` populated |

---

## Issues Found

### `Execution/Areas/AI Exploration.md`

**Dataview / Frontmatter**
- Efforts query uses `WHERE type = "effort"`. Spec defines the type value as `effort-map`. This mismatch will cause the Efforts callout to return zero results regardless of what's in the Efforts folder. Affects virtually all area maps — see note at end of this section.

---

### `Execution/Areas/TTC.md`

**Frontmatter**
- `domain: ttc` — the standard three Dataview callouts (Atlas support, Efforts, Projects) are entirely absent. The note has a completely custom structure that doesn't match the area-map template. This may be intentional but is non-compliant.

**Dataview — multiple issues**
1. `FROM "Execution/Projects/"` with `WHERE area = this.note.link` — should be `this.file.link`. `this.note.link` is not valid Dataview syntax and will fail.
2. `FROM "Calendar/Doctor Appointments"` — this path does not exist. Doctor appointment notes are stored at `Atlas/Reference Notes - Doctor Appointments/`.
3. `FROM "Atlas/Dots/Area Support Notes"` — this path does not exist. Correct path is `"Atlas/Support Notes - Area"`.

---

### `Execution/Areas/Travel.md`

**Dataview**
- Efforts query uses `WHERE type = "effort-map"` ✓ — this is the only area map with the correct value.
- Trip list query uses `WHERE trip-status = "complete"`. Spec defines the conventional value as `completed` (not `complete`). This query will miss all three trips currently marked `complete`.

---

### `Execution/Areas/Visits.md`

**Dataview**
- Visit list query uses `WHERE visit-status = "complete"`. Same issue as Travel.md — spec says `completed`.

---

### Systemic — All Area Maps (except Travel.md)

**Dataview**
- Every area map's Efforts callout queries `WHERE type = "effort"`. The spec defines the type value for effort notes as `effort-map`. Affected files: `AI Exploration.md`, `Budgeting.md`, `Cooking.md`, `Fitness.md`, `Friends & Family.md`, `Home Decor.md`, `Home Maintenance.md`, `Knitting.md`, `Lou.md`, `Medical.md`, `Personal Workflows.md`, `Productivity Stack.md`, `Purchases.md`, `Taxes.md`, `Visits.md`, and `TTC.md`. Travel.md is the only exception and is correct.

---

### `Execution/Efforts/Establish Financial Foundation.md`

**Frontmatter**
- `type: effort` — wrong. Spec requires `type: effort-map`.
- `area:` property is absent — required per spec.
- Has `start-date` — not a spec-defined property for effort-map notes.
- Body is free-form notes with no Dataview callouts. Spec says effort-map body should contain a collapsed Atlas callout and a collapsed Projects callout.

---

### `Execution/Efforts/2026-08 Portland Planning.md`

**Frontmatter**
- `area: ["[[Travel]]"]` — stored as a list. Spec defines `area` as a single wiki-link. Functionally this may work in Dataview but is non-conformant with the spec property type.

---

### `Execution/Projects/(2026 Lou Stash Cardigan) Knit Cardigan for Lou.md`

**Frontmatter**
- Uses `date-start` and `date-end` instead of the spec-defined `start-date` and `end-date`.
- Missing `nickname` property.
- Missing `folder-name` property.
- Has `knit-for` and `rank` — undefined properties per spec.
- `area: "[[Knitting]]"` ✓

---

### `Execution/Projects/(archive bear) archive bear notes system.md`

**Frontmatter**
- `area:` is blank — required per spec.

**Dataview**
- Support Notes query: `FROM "Atlas/Dots/Project Support Notes"` — path does not exist. Correct path: `"Atlas/Support Notes - Project"`.

---

### `Execution/Projects/(bday party) plan 32nd birthday party.md`

**Frontmatter**
- `area:` is blank — required per spec.

---

### `Execution/Projects/(budget refresh) refresh ynab budget 2026.md`

**Frontmatter**
- `area: "[[Finance]]"` — no area map named `Finance` exists in the vault. The finance-domain areas are `Budgeting`, `Purchases`, and `Taxes`. This is a broken link.

---

### `Execution/Projects/(E&P wedding outfit) pick out outfit for E&P wedding.md`

**Frontmatter**
- `area: ["[[Travel]]"]` — list format; spec defines `area` as a single wiki-link.

---

### `Execution/Projects/(E&P wedding travel) Book flights and hotel for E&P's wedding.md`

**Frontmatter**
- `area: ["[[Travel]]"]` — same list-format issue as above.

---

### `Execution/Projects/(fair play) implement fair play system.md`

**Frontmatter**
- `area:` is blank — required per spec.

---

### `Execution/Projects/(home redesign) redecorate apartment within agreed budget.md`

**Frontmatter**
- `area:` is blank — required per spec.

**Dataview**
- Support Notes query: `FROM "Atlas/Dots/Project Support Notes"` — path does not exist. Correct path: `"Atlas/Support Notes - Project"`.

---

### `Execution/Projects/(layoff note) put together note for a layoff.md`

**Frontmatter**
- `area:` is blank — required per spec.

---

### `Execution/Projects/(lou office decor) redecorate Lou's office.md`

**Frontmatter**
- `area` property is **missing entirely** (not even present as a blank key) — required per spec.

---

### `Execution/Projects/(meal planning agents) design agentic framework for meal planning.md`

No issues. ✓

---

### `Execution/Projects/(moment course) complete moment photography course.md`

**Frontmatter**
- `area:` is blank — required per spec.

---

### `Execution/Projects/(new macbook) purchase a new macbook.md`

**Frontmatter**
- `area:` is blank — required per spec.

---

### `Execution/Projects/(taxes 2025) file 2025 taxes.md`

**Frontmatter**
- `area: "[[Finance]]"` — broken link. No `Finance` area map exists. Likely intended to be `[[Taxes]]` or `[[Budgeting]]`.

---

### `Execution/Projects/(taxes 2026) file 2026 taxes.md`

**Frontmatter**
- `area:` is blank — required per spec.

---

### `Execution/Projects/(update ucsf) send update to ucsf on new next steps.md`

**Frontmatter**
- `area: "[[TTC]]"` ✓

**Dataview**
- Support Notes query: `FROM "Atlas/Dots/Project Support Notes"` — path does not exist. Correct path: `"Atlas/Support Notes - Project"`.

---

### `Execution/Projects/Knitting Projects/` — all 8 notes

**Type / Location**
- `type: knitting-project` — not a spec-defined note type. No corresponding template is in the active templates folder; the template is in `x/Templates/Hold/`.
- Location: `Execution/Projects/Knitting Projects/` — the spec does not define this subfolder. All projects are expected at `Execution/Projects/` directly.
- Properties (`knit-for`, `rank`, `parent-map`) are not defined in the spec for any note type.

---

### `Atlas/Support Notes - Area/AI Playbook Wishlist.md`

**Frontmatter**
- `type: list` — not a spec-defined type. Should be `area-support`.

---

### `Atlas/Support Notes - Area/Chicken Broth.md`

**Frontmatter**
- `type: area-map` — wrong. This note is located in `Atlas/Support Notes - Area/` and supports the Cooking area. Should be `type: area-support`.

---

### `Atlas/Support Notes - Area/Knitting Wish List.md`

**Dataview**
- `FROM "Execution/Projects/Knitting Projects"` — references a non-spec subfolder.
- `WHERE type = "knitting-project"` — not a spec-defined type.
- References `knit-for` and `rank` — not spec-defined properties.

_(These all follow from the non-spec knitting-project pattern; not independent bugs.)_

---

### `Atlas/Reference Notes - Doctor Appointments/` — all 4 notes

**Type / Location**
- `type: doctor-appointment` — not a spec-defined note type.
- Location: `Atlas/Reference Notes - Doctor Appointments/` — not a spec-defined folder.
- TTC.md queries these from `Calendar/Doctor Appointments` (wrong path); Home.md queries them from `Atlas/Reference Notes - Doctor Appointments` (path exists in vault but is not in spec).

---

### `Atlas/Reference Notes - Trip/2026-04 NYC.md` and `2026-04 San Diego.md` and `2026-05 Santa Barbara.md`

**Frontmatter**
- `trip-status: complete` — spec defines the conventional value as `completed`. All three completed trips use `complete`, which also means they won't surface in the Travel.md "Complete" callout (even after fixing that query to use `completed`).

---

### `Atlas/Reference Notes - Visit/2026-07 Joslyn Parents.md`

**Frontmatter**
- `destination:` is blank — spec defines this as a required property.

---

### `Atlas/Reference Notes - Visit/2026-08 Weber Parents.md`

**Frontmatter**
- `date-start: 0206-08-20` — likely a typo; should be `2026-08-20`.
- `destination: San Francisco` ✓

---

### `Atlas/Reference Notes - Visit/2026-10 Katrina & Jon.md`

**Frontmatter**
- `destination:` is blank — spec defines this as a required property.

---

### `Calendar/Daily-Notes/2026-04-07.md`

**Frontmatter**
- `date: 2026-04-07T08:05:00` — spec defines the date property as `YYYY-MM-DD`. Includes a time component.

---

### `Calendar/Daily-Notes/2026-04-11.md`, `2026-04-12.md`, `2026-04-16.md`

**Frontmatter**
- `date: 2026-06-11` — Templater expression was not processed when the note was created. The raw template tag is stored literally as the property value.

---

### `x/Templates/Template - Area Note.md`

**Dataview**
- Efforts callout queries `WHERE type = "effort"`. Should be `WHERE type = "effort-map"`. This bug in the template is the source of the systemic issue across all area maps.

---

### `x/Templates/Template - Project Support.md`

**Template**
- Comment reads `// Auto-move to Projects folder`. The `tp.file.move()` target is `"Atlas/Support Notes - Project/"`, which is in Atlas — not Projects. Stale comment.

---

### `x/Templates/Hold/Template - Doctor Appointment.md`

**Template**
- `type: doctor-appointment` — not a spec-defined type.
- Comment: `// Auto-move to Projects folder`. Move target is `"Calendar/Doctor Appointments/"` — neither Projects nor an existing folder. Stale comment.

---

### `x/Templates/Hold/Template - Knitting Project.md`

**Template**
- `type: knitting-project` — not a spec-defined type.
- Comment: `// Auto-move to Projects folder`. Move target is `"Execution/Projects/Knitting Projects/"` which is technically within Projects but the comment is still misleading. Minor.

---

### `Home.md`

**Dataview**
- Appointments query: `FROM "Atlas/Reference Notes - Doctor Appointments"` — references a non-spec folder. Inconsistent with TTC.md's (broken) query which uses `Calendar/Doctor Appointments`.
- Domain callout for "Realtionships" [sic] — typo in the callout label (not a Dataview issue but worth noting).

---

## Clean

- `Atlas/Support Notes - Project/` — all 7 notes have correct `type: project-support` and wiki-link `project` properties. ✓
- `Atlas/Support Notes - Effort/` — empty, but folder exists as required. ✓
- `Execution/Areas/` structural folders — all 17 area maps have `type: area-map` and a populated `domain`. ✓
- `Execution/Efforts/2026-08 Portland Planning.md` — correct type, status, and Dataview queries (minor list-format issue on `area` noted above). ✓
- `x/Templates/Template - Daily Note.md` — correct frontmatter, no `tp.file.move()`. ✓
- `x/Templates/Template - Effort Note.md` — correct type, properties, move target. ✓
- `x/Templates/Template - Effort Support.md` — correct type, properties, move target. ✓
- `x/Templates/Template - Trip.md` — correct properties, move target. ✓
- `x/Templates/Template - Visit.md` — correct properties, move target. ✓
- `x/Templates/Template - Area Support.md` — correct properties, move target. ✓
- `Execution/Projects/(meal planning agents)` — fully compliant project note. ✓
- `Execution/Projects/(E&P wedding outfit)` and `(E&P wedding travel)` — compliant except list-format `area`. ✓

---

## Ambiguities

**1. Daily Notes location — `Calendar/` vs `Calendar/Daily-Notes/`**
The spec states that daily notes belong in `Calendar/` and that the Daily Notes plugin handles placement. All daily notes are currently in `Calendar/Daily-Notes/`. This is likely a plugin configuration choice. The spec doesn't mention the subdirectory. **Assumption:** flagged as a minor location discrepancy; may be intentional plugin config. The Home.md query `FROM "Calendar"` is recursive and will still find them.

**2. `knitting-project` and `doctor-appointment` systems**
Both note types (`knitting-project`, `doctor-appointment`) are coherently structured with their own templates, folders, and query patterns. They appear to be intentional extensions to the vault that predate or sit outside the current spec. **Assumption:** flagged as non-spec (because the spec is the source of truth), but acknowledged as a self-consistent parallel system. The Hold placement of the knitting template may indicate it's being deprecated.

**3. `area` as a list vs. single link**
Several notes use `area` as a YAML list (`- "[[Travel]]"`) while the spec defines it as a single wiki-link. Dataview generally handles both forms, but the spec's property table says `link` (singular). **Assumption:** flagged as non-conformant; may work in practice.

**4. `complete` vs. `completed` — system-wide status value**
The spec defines the conventional values for `trip-status` and `visit-status` as `upcoming` and `completed`. The vault consistently uses `complete` (without the -d). This affects three trip notes and both area-map queries. Since the spec is the source of truth, all instances are flagged as non-compliant. If `complete` is the intended value, the spec should be updated.

**5. `Home.md` — no frontmatter**
The spec describes `Home.md` as the entry point but does not define any required frontmatter for it. **Assumption:** no frontmatter is correct for this file; not flagged.
