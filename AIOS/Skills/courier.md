---
up:
  - "[[Skill Map]]"
related:
  - "[[collator]]"
created: 2026-04-02
collections:
  - "[[Skills]]"
rank: 4.4
status: Active
system:
  - "[[Courier System]]"
triggers:
  - send this to
  - share this with
  - copy this to
  - duplicate to
  - send to the team
  - share with the team
  - courier this
  - move to Team folder
  - share this with full context
  - collate and send
  - collate and share
  - send this with context
  - share with the team with full context
  - full context share
  - collate and courier
dependencies: []
name: courier
description: |
  Duplicates a note from the user's Ideaverse to another ideaverse (e.g., a team vault) for sharing. Handles path resolution, confirms the destination exists, and preserves the file intact. Use this skill whenever the user says "send this to," "share this with the team," "copy this to," "duplicate to," "courier this," or any variation of moving a file from their Ideaverse to another location — especially when the destination is another vault or team folder. When the user asks to share with "full context," run collator first, then courier the enriched file.
updated: 2026-05-10
---

# Ideaverse Courier

Duplicates a note from the user's Ideaverse to another ideaverse or shared location.

## When to Use

When the user wants to share a note with their team or place a copy in another vault. The courier handles the mechanics: confirming access, resolving paths, and copying the file.

## Known Destinations

These are the ideaverses and shared locations the courier knows about. The user fills this in as they set up shared destinations. If the user names a destination not on this list, ask for the path and offer to add it here.

| Destination | Host Path         | Typical Use                  |
| ----------- | ----------------- | ---------------------------- |
| Team Vault  | `/team file path` | Shared vault with your team  |

Within a team vault, common drop locations might include a folder named after the user (e.g., `Calendar/{your name}/`) for their shared notes.

This table should be updated as new destinations are established.

## Instructions

### Step 1 — Confirm Source and Destination

Identify the file the user wants to send and where it should go. If either is ambiguous, ask.

### Step 2 — Check Access

Verify the destination directory is mounted and writable. If not, use `request_cowork_directory` to request access. The vault-map principle of controlled apertures applies: read access to another ideaverse does not imply write access. Always confirm.

### Step 3 — Check for Unresolved Links (Optional Collation)

If the user asks to share with "full context" or the note has wiki-links that won't resolve in the destination, flag it:

- "This note has [N] wiki-links that won't resolve in [destination]. Want me to run the collator first?"

If the user says yes, run collator on the source note before copying. If they say no (or just want a quick share), copy as-is.

### Step 4 — Copy the File

Duplicate the file to the destination. The original stays untouched in the Ideaverse. Use the same filename unless the user specifies otherwise.

If a file with the same name already exists at the destination, ask the user whether to overwrite or rename.

### Step 5 — Confirm Delivery

After copying, verify the file exists at the destination and report back: "Copied to [destination path]."

## Rules

- Never move — always copy. The original stays in the Ideaverse.
- Never write to another ideaverse without explicit permission from the user in the current conversation.
- Never modify the source file during courier operations. If collation is needed, that happens as a separate step before the copy.
- If the destination vault has its own CLAUDE.md or vault-map, do not modify those files.
- Always confirm before overwriting an existing file at the destination.
- If the user specifies a destination during the request, carry it through any collator pre-step so they aren't asked twice.
