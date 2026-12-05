---
up:
  - "[[Skill Map]]"
related:
  - "[[daily-brief]]"
created: 2026-04-18
collections:
  - "[[Skills]]"
rank: 3
status: Active
system:
  - "[[Daily Trident System]]"
triggers:
  - daily log
  - log this
  - journal this
  - interstitial journal
dependencies: []
name: daily-log
description: |
  Automated interstitial daily log. Scans all Cowork sessions and file changes, then writes timestamped entries to today's daily log. Fully hands-off.
updated: 2026-05-10
---

# Daily Log

Automated. The user doesn't touch this. The AI builds it by scanning what happened.

## User Q&A

A record of your answers to the first-run questions. Once configured, these persist across runs.

- **Which time zone should this skill default to?** Pacific (PT) — America/Los_Angeles
- **Scan cadence — hourly, every two hours, or different?** A few times a day (morning, midday, evening)
- **Run every day, or skip some?** Every day

## Timezone

**All timestamps in this skill are PT (America/Los_Angeles). Always.** This applies to the file's date in the filename, every `## HH:MM AM/PM {timezone}` entry heading, and any time references in the Daily Wrap. The `{timezone}` suffix is required on every entry heading — never omit it.

Most computer system clocks usually default to UTC. Convert UTC → {timezone} before writing. Make sure to account for any daylight savings time changes. Never write a UTC time as if it were local. Never write a timestamp in the future. If you cannot determine the current {timezone} time with confidence, state the uncertainty in the header.

**Carefully double check timezones of shared calendars** that might have been shared from a different time zone, and make sure they are properly converted and displayed for the user in the user's {timezone}.

## File

- Path: `AIOS/History/YYYY-MM-DD Daily Log.md`
- **Do NOT use the Daily Template.** That template is daily notes (which, in the ACE Folder Framework, go in `Calendar/Days/` (aka for journaling notes; but may very well be unique for this user)). None of that belongs in an automated log.

### Front Matter
- Use this minimal scaffold when creating the file:

```markdown
---
up:
  - "[[YYYY-MM-DD]]"
related:
  - "[[YYYY-MM-DD Daily Brief]]"
created: YYYY-MM-DD
---
# Daily Wrap

# Log
```

## How It Works

1. **Create** today's daily log using the minimal scaffold above if the file doesn't exist. Do not pull from the Daily Template.
2. **Scan sessions** — use `list_sessions` (limit 50+) to find all Cowork, Chat, and Code sessions active today ({timezone}).
3. **Read transcripts** — use `read_transcript` on each session to understand what happened. Skip trivial/empty sessions.
4. **Scan files** — check for recently modified files in the Ideaverse to catch work done outside of Cowork.
5. **Write entries** under `# Log` in reverse chronological order (newest at top).
6. **Write the Daily Wrap** — a brief narrative paragraph summarizing the day's arc.

## Entry Format

- Heading: `## HH:MM AM/PM {timezone}` — **{timezone} suffix required on every entry.** If the system clock is UTC, convert first. If the local {timezone} time can't be determined with confidence, omit the entry rather than guess. Examples: `## 8:00 AM {timezone}`, `## 12:00 PM {timezone}`, `## 2:58 PM {timezone}`.
- Emoji-prefixed bullet points for quick scanning (🔧 fix, 💡 idea, 📝 note, ☀️ weather, 📦 logistics, 📧 email, ✅ task, 🗓️ calendar).
- Use your human's words when they appear in transcripts. Don't rewrite.
- Keep entries concise — what happened, what mattered, what shifted.

## Schedule

- **All times are in the timezone {timezone}.** (Configured via the Timezone callout above.)

- **Morning (~8:00 AM {timezone}):** Create today's daily log file. Optionally seed with calendar preview.
- **Every 1-2 hours during the day {timezone}:** Scan sessions and file changes. Add new `# Log` entries only if the user was active. Do NOT write the Daily Wrap yet.
*Cadence: a few times a day — morning, midday, evening PT.*

- **5:00 PM {timezone}:** Write the first `# Daily Wrap`. Update it on each subsequent run until end of day.
- **End of day ~11:00 PM {timezone}:** Final scan. Finalize the `# Daily Wrap`.
- **Run every day?** Yes — runs daily including weekends.

## What belongs in the log

The daily log is about **the user** — what they worked on, said, decided, created, and where their attention went. It is their interstitial journal, not a system activity feed.

- **The user's work**: writing, brainstorming, conversations, decisions, ideas, logistics
- **The user's words**: quote them from transcripts when possible — don't rewrite
- **Meaningful AI work on his behalf**: a *one-line* note that a briefing or review completed. **One line. No summary of contents.** The brief itself is the artifact — the log entry is just a marker that it ran. If you find yourself writing a second sentence, delete the entry.

	- ✅ **Like this:** `📝 Daily Brief generated.`
		- ❌ **Not like this:** `📝 Daily Brief generated for Wednesday May 6, 2026. Pencils Down day two — LYAI architecture standing, today is recording. Top of "What's Next": watch colleague's Loom tour, pick three lessons, record. Writing blurb for collaborators + preview is the freshest deliverable…` *(This duplicates the brief. The log is not a brief-of-the-brief.)*
- **Context that shaped his day**: weather, calendar events he engaged with, conversations

## What does NOT belong in the log

- **Automated scan reports.** Never write "Daily log update (automated)" entries. The log is not a changelog of itself.
- **Repetitive hourly status updates.** One entry per meaningful event, not one per cron run.
- **Robot noise on quiet days.** If the user did nothing, the log should be nearly empty. Don't fill space with automated data.

## Rules

- Never fabricate entries. Only log what actually happened.
- If a session transcript is empty or trivial, skip it.
- Group related work from the same session into one timestamped entry.
- The Daily Wrap is a narrative, not a list — what was the shape of the day.
- On days with no interactive sessions from the user, keep the log minimal.


## More Examples

### Less is more
✅ **Like this:**
💡 **Sherpa System — universal questions drafted.** Pulled on yesterday's Autobuilder seed (dump what you know / don't know → AI asks 7–15 questions → AI builds the MOC) and turned it into a portable scaffolder anyone could use. 

❌ **Not like this:** 
💡 **Sherpa System — universal questions drafted.** Pulled on yesterday's Autobuilder seed (dump what you know / don't know → AI asks 7–15 questions → AI builds the MOC) and turned it into a portable scaffolder anyone could use. Draft is **Core 9 + Optional 3**: Topic, Why now, What you already know, What you don't know, Who is this for, What you want more of (plain-language Knowledge Index), How you're approaching it (plain-language Archetypes), Existing landmarks, What's NOT in scope — plus optional Time horizon, Success criterion, Shape preference. Push-back to settle: whether Sherpa should *teach* the Knowledge Index/Archetypes one-liner before asking #6 and #7, since course buyers won't have the framework yet.


## First Run, Best Practice
- **Run it now**. Have user click on the Scheduled section in the Claude sidebar, and then click **"Run now"** on the new daily-log task (and any other newly scheduled task). This lets you pre-approve the tools they need (file access, connectors, etc.) so future runs don't pause waiting on permission prompts. 