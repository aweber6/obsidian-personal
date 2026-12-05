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
Welcome to the **と Chronicler System.** There are a few core uses. 

***The first use case*** is where you are having a conversation with AI and you think to yourself, "There are a lot of good things in here I don't want to lose or forget or misplace." So, just tell AI, *"Save this verbatim"* and it will save it [[verbatim]] for you in a new timestamped note. What a relief! 

***The second use case*** is when you want a [[summarizer]] for whatever conversation or article or video or chunk of text you are interested in referencing later. The most common situation is a meeting where you want to have the best meeting note possible—where it gives you a summary, key takeaways, topics covered, next steps, *and* the verbatim transcript underneath.

***A third use*** case called [[quick-append]] is for when you just want AI to quickly add a bit of text into your daily note without really thinking about it.

---

When (and how) to use:

- You're mid-conversation with AI and a passage is too good to lose. Reach for **verbatim**.
- You just finished a meeting, call, or long thinking session and want a structured readout you can scan later. Reach for **summarizer**.
- You want to capture a quick thought into today's daily note without breaking flow. Reach for **quick-append**.

When **not** to use:

- For permanent, evergreen notes. The Chronicler saves _what was said_ — not refined thinking. Process a chronicle into your Atlas later if it earns the seat.
- To dump every conversation. Most don't need saving. Save what's worth returning to.

How to use. Invoke by saying:

- "save this verbatim" / "verbatim to a new note"
- "summarize this meeting" / "BLUF this" / "run the summarizer"
- "quick append this to my daily note" / "jot this down"

Skills used:

- [[verbatim]] — captures the exchange word-for-word in a new timestamped note. No edits, no summary.
- [[summarizer]] — adds a four-part structure on top of a verbatim capture (BLUF, Key Takeaways, Topics, Next Steps), transcript preserved underneath.
- [[quick-append]] — drops a chunk into your daily note (or another named note) with a small timestamp marker. No analysis, no rewrite.

The Chronicler hand-off:

- Verbatim and summarizer save to `AIOS/History/` with a `YYYY-MM-DD Description` filename. Quick-append lands in `Calendar/Days/` by default.
- Summarizer depends on verbatim — it doesn't replace the transcript, it sits on top of it. You always have the source.

---

Proper Examples:

- _"Save this verbatim — title it 'Strategy on the LYAI launch.'"_ The transcript lands in `AIOS/History/` as a timestamped note. Nothing edited, nothing summarized.
- _"Summarize this meeting."_ Summarizer writes the four-part structure (BLUF first) and keeps the verbatim transcript at the bottom.
- _"Quick append: revisit the Sherpa intro tomorrow."_ One line lands under today's daily note with an HH:MM marker. Back to work.

Improper Examples:

- _Asking the summarizer to rewrite the transcript._ The transcript stays verbatim. The summary sits on top of it.
- _Using verbatim as a way to "remember everything."_ It's an archive, not a memory system. If you save it, know why.
- _Appending to the daily note when the chunk deserves its own note._ If it has a topic, give it a home. Don't bury it in today's log.