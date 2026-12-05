---
type: project-support
project: "[[(vault structure playbook) build vault structure change playbook]]"
---
# PLAYBOOK: Vault Architecture Change

**Status:** Active  
**Version:** v1  
**Scope:** PersonalVault — any change requiring updates to the spec document and/or Templater templates

---

## Background Context

PersonalVault is an Obsidian vault governed by three layers: a spec document (`x/VaultDocs/PersonalVault Specification.md`), Templater templates (`x/Templates/`), and existing notes throughout the vault. These three layers must stay in sync. When a change is made to vault architecture — adding or removing a property, renaming a property, changing a file naming convention, adding a domain or area, or any other change that affects how notes are structured — it must propagate across all three layers. This playbook governs that propagation.

---

## Trigger

A change to the vault architecture is requested — specifically, any change that requires updating the spec document or a Templater template in order to keep future notes correct and audits accurate.

---

## Inputs

- A plain-language description of the requested change. May be loosely specified; the executor formalizes it in Step 1.

---

## Outputs

- Updated spec document
- Updated Templater template(s)
- Patched existing notes of the affected type(s)
- Completion summary in chat

---

## ▸ STEP 1 — Formalize the Change

**When:** Immediately upon receiving the change request, before touching any files.

**Instructions:**

1. Read `x/VaultDocs/PersonalVault Specification.md` in full.
2. Identify the Templater template(s) affected by the requested change. Read each from `x/Templates/`.
3. Interpret the requested change into a precise definition. Resolve any ambiguity using the spec as the source of truth for existing conventions (property names, types, allowed values, naming patterns, etc.).
4. Check for conflicts: determine whether the proposed change contradicts or creates tension with anything already defined in the spec (e.g. a property name already in use on another note type, a naming convention that conflicts with an existing pattern, a Dataview query dependency that would break). If a conflict is found, surface it with a plain-language explanation and a proposed resolution. Wait for explicit direction before proceeding.
5. Identify all existing notes in the vault that will require patching. Use `type` frontmatter property to locate notes of the affected type(s).
6. Output the following structured block and stop. Do not modify any files until confirmation is received.

**Success Criteria:**

- The formalized change definition is unambiguous — no open design questions remain.
- All affected files (spec, template(s), existing notes) are identified and listed.
- Any conflicts are surfaced with a proposed resolution before proceeding.
- No files have been modified.

**Example:**

> **Requested change:** "Add a `priority` property to Project notes."
> 
> **Formalized Change Definition**
> 
> **Change:** Add a new frontmatter property `priority` to Project notes.  
> **Affected note type:** `project`  
> **Allowed values:** `high`, `medium`, `low` (string)  
> **Default value on creation:** `medium`
> 
> **Spec edit:** Add `priority` row to the Project Note property table in the spec, after `status`. Define type as string, allowed values as `high`, `medium`, `low`, default `medium`.  
> **Template edit:** Add `priority: medium` to the frontmatter block in `x/Templates/Template - Project Note.md`, after the `status` property.  
> **Existing notes to patch:** 14 notes in `Execution/Projects/` with `type: project`. Full list: [list of file paths]
> 
> **Confirm to proceed, or reply with changes.**

**Response Format:**

```
**Formalized Change Definition**

**Change:** [one-sentence description]
**Affected note type(s):** [list]

**Spec edit:** [plain-language description of exact edit]
**Template edit(s):** [plain-language description of exact edit per template]
**Existing notes to patch:** [count] notes. Full list:
- [file path]
- [file path]
- ...

[If conflict detected:]
**⚠ Conflict detected:** [plain-language description of conflict]
**Proposed resolution:** [proposed resolution]
**Direction needed before proceeding.**

[If no conflict:]
**Confirm to proceed, or reply with changes.**
```

---

## ▸ STEP 2 — Execute the Changes

**When:** Explicit confirmation has been received from the human. Do not begin this step until confirmation is given in the chat.

**Instructions:**

1. Update `x/VaultDocs/PersonalVault Specification.md` with the confirmed spec edit.
2. Update the affected Templater template(s) in `x/Templates/` with the confirmed template edit(s).
3. Patch all existing notes listed in the confirmed change definition:
    - Apply the change mechanically and uniformly across all affected notes.
    - If a note cannot be patched cleanly (e.g. unexpected structure, missing expected property, ambiguous formatting), skip it and add it to the exceptions list. Do not make a best-effort patch on ambiguous notes.
    - Continue patching all remaining notes regardless of exceptions encountered.

**Success Criteria:**

- The spec reflects the confirmed change exactly.
- All affected templates reflect the confirmed change exactly.
- All patchable existing notes have been updated.
- Any notes that could not be patched cleanly are recorded with file path and reason.

---

## ▸ STEP 3 — Completion Summary

**When:** All patches from Step 2 are complete.

**Instructions:**

Output a structured completion summary in chat. Do not write any document to the vault.

**Success Criteria:**

- Summary confirms which layers were updated (spec, template(s), existing notes).
- File counts are accurate.
- All exceptions are listed with file path and enough detail for the human to resolve manually.

**Response Format:**

```
**✓ Vault Architecture Change Complete**

**Change applied:** [one-sentence description]

**Files updated:**
- Spec: `x/VaultDocs/PersonalVault Specification.md`
- Template(s): [list]
- Existing notes: [count] patched

**Exceptions — manual review required:**
- [file path]: [reason could not be patched]
- [file path]: [reason could not be patched]

[If no exceptions:]
- None. All notes patched successfully.
```
