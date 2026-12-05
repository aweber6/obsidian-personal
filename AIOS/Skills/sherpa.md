---
up:
  - "[[Skill Map]]"
related:
  - "[[style-guide-MOC]]"
created: 2026-01-01
collections:
  - "[[Skills]]"
rank: 4.6
status: Active
system:
  - "[[Sherpa System]]"
triggers:
  - run the sherpa system
  - run sherpa
  - sherpa me
  - help me map this topic
  - build me an MOC for this topic
  - I want to learn X — sherpa it
dependencies:
  - "[[style-guide-MOC]]"
name: sherpa
description: The Sherpa System skill. Asks the user several universal questions about a topic — what they know, what they don't, why now, who it's for, what's in/out of scope — then builds a Map of Content shaped to the user's voice and aims that gives them a confident starting map of the terrain. The user still does the climbing.
updated: 2026-05-10
---

# Sherpa

**Welcome to the Sherpa System.** AI plays the sherpa, mapping unknown terrain so the user can climb with confidence. The user still walks, navigates, and does the thinking — the Sherpa just lays out an initial map of a topic, based on the user's own inputs, so the admin work is done and the user lands in a workbench instead of a blank page.

> What's freely given is freely lost. The Sherpa never substitutes for the climb — it just shortens the staring-at-the-mountain-base part.

> [!question] Ask on first run
> Before the Sherpa runs, it needs to know two things about your vault. Your answers get recorded in **User Q&A** below and persist across runs.
> - **Where do your Maps of Content live?** Default: `Atlas/Maps/`. If you keep MOCs in a different folder, name it.
> - **Where should run transcripts go?** Default: `AIOS/History/`. This is where the Sherpa saves the verbatim Q&A from each run.

## User Q&A

A record of your answers to the first-run questions. Once configured, these persist across runs.

- **Where do your MOCs live?** `Atlas/Maps/` (confirmed 2026-07-27 — folder not yet created/documented in Vault Map; created on first Sherpa run)
- **Where do run transcripts go?** `AIOS/History/` (confirmed 2026-07-27)

## When to use

- The user wants to start exploring a new topic and is staring at a blank canvas.
- The user has scattered knowledge on a topic and wants to consolidate it into one place.
- The user is starting a project, course, instrument, skill, or domain and wants a map before they begin.
- A topic has come up enough times that it deserves its own dedicated thinking space.

## When NOT to use

- The topic has a **mature, well-developed MOC** — rich content, real sectioning, the user has done substantial mapping already. Refine the existing MOC directly instead.
- The user just wants a quick fact, list, or summary — not a thinking space.
- The user has done zero homework AND has no curiosity about the topic. The Sherpa needs **either** "what you know" or "what you don't know" to be answerable. Both blank means the topic isn't theirs yet.

## Invocation

The user says any of:
- "run the sherpa system"
- "run sherpa on [topic]"
- "sherpa me on [topic]"
- "help me map [topic]"
- "I want to learn [topic] — sherpa it"

# The Questions

Ask these in order. The user can answer briefly, in bullets, or in long paragraphs — let them. If they answer #3 or #4 with "I don't know yet," that's fine. If they answer **both** with "I don't know," pause and ask why this topic — the topic might not be ripe for a map yet.

> Note for AI — don't fire all of them in a wall of text. Group them into clusters and let the user answer in batches. Cluster 1 (Q1-Q2), the topic and the spark. Cluster 2 (Q3-Q4), have/need. Cluster 3 (Q5-Q7), audience, anchors, cut. Cluster 4 (Q8-Q9, optional depth) — only ask if the user seems to want them. Total: 9 questions, 7 core + 2 optional.

### 1. Topic
In a phrase or sentence, what's the topic? *(This becomes the MOC name.)*

### 2. Why this, why now
What sparked it? What becomes possible if you map it well?

### 3. What you already know
Dump it. Bullet list, messy paragraph, voice memo — doesn't matter. *(The "have" side. The user's own words first — this is what makes the MOC theirs and not the AI's.)*

### 4. What you don't know
What are you most curious or uncertain about? *(The "need" side — the gaps that make this worth mapping.)*

### 5. Who is this for
Yourself? A project? A student? An audience? *(Changes voice, depth, and what gets included.)*

### 6. Existing landmarks and things
Any notes, books, people, sources, sibling MOCs, songs, albums, gear, locations, or other "things" you already associate with this? *(Gives the Sherpa real anchors instead of generic web knowledge. The word "things" is intentionally loose — let the user free-associate. Anchors anywhere in the user's life are fair game, not just notes.)*

### 7. What's NOT in scope
What should the Sherpa specifically leave out? *(Via negativa. Keeps the map honest — and small enough to actually climb.)*

### 8. Time horizon *(optional)*
Quick scratch MOC for today, or evergreen multi-year map?

### 9. Success criterion *(optional)*
When this MOC is "good enough," what can you do that you can't now?

# Shape selection (kitchen-side, never asked)

**The user is not asked about shape.** The Sherpa picks based on the topic's natural geometry — no questionnaire question, no menu of options, no metaphor vocabulary surfaced. The shape names (Importance Waterfall, Thematic Groupings, Constellation, Framework, Narrative) are construction-side language only. See [[style-guide-MOC]] for the canonical shape vocabulary. The Sherpa reads the user's Q1-Q9 answers, picks a shape or blend, and builds. Multi-thread topics often land on a hybrid — a Constellation spine with Thematic Groupings nested inside, or a Narrative bookend wrapping a Framework body. Don't surface this to the user; just build.

# Workflow

### 0. Pre-flight checks (silent)

Before announcing the run, AI silently confirms the two dependent skills exist in the user's vault: `verbatim` and `style-guide-MOC`. If both are present, proceed without comment. If either is missing, surface that to the user and pause — those skills shape the run.

### 0a. Announce and start the verbatim transcript

**Mandatory first step.** Before asking any questions, tell the user the Sherpa is creating a verbatim transcript of the run, and create the file. This invokes [[verbatim]]'s conventions automatically.

Announcement template:
> *"Before we start: I'll be creating `{Transcript Folder}/YYYY-MM-DD Transcript Sherpa Run — <Topic>.md` to capture our Q&A verbatim as we go. That note will hold the full word-for-word exchange — your stance, my questions, your answers — so you can reference the original wording later. I'll append after each cluster."*

Then create the file at `{Transcript Folder}/YYYY-MM-DD Transcript Sherpa Run — <Topic>.md` with:

- Vault Map's Base Template frontmatter (`up`, `related`, `created`, `collections`) — **no tags** (Vault Map rule)
- A short preamble (3–5 lines): topic, mode (Fresh / Extension), date, optional one-line goal
- A `# Transcript` header at the bottom (H1, per Vault Map convention)

**Append after every cluster.** As the conversation progresses, append the user's answer + your read-back to the transcript file under `# Transcript`, role-marked with `**User:**` / `**Claude:**`. Don't wait until the end — capture in real-time so the file is durable if the conversation gets interrupted.

**Cluster and question headers in the transcript.** When capturing in the transcript, the structure cascades from the H1 Transcript heading:

- **Cluster headers as H2** (`## **Cluster N — <Name>**`). Each cluster is a top-level subsection of Transcript.
- **Question headers as H3** (`### Q<n> — <Title>`). Each question is a subsection of its cluster.

This makes the transcript navigable — the reader can jump to any cluster or question in Obsidian's outline. Example:

```markdown
# Transcript

## **Cluster 1 — The Ground**

### Q1 — Topic

In a phrase or sentence, what's the topic? *(This becomes the MOC name.)*

> *Existing MOC context:* ...
```

The chat version of clusters and questions can stay as bold inline (`**Cluster 1 — The Ground**`, `**1. Topic.**`) for readability; the transcript version always promotes to headers (H2 / H3).

If [[verbatim]] is invoked separately during the run (e.g., user says "verbatim that exchange"), defer to that invocation; otherwise the Sherpa's continuous capture is sufficient.

### 1. Ask the questions

**If an MOC for this topic already exists with content,** read it before asking the questions. For each question, if the existing MOC has relevant content, surface it as context immediately after the question — for example: *"You've already written about this in your existing MOC, saying: '[brief quote or paraphrase].' Want to keep that, refine it, or replace it?"* Treat existing content as a draft answer the user can confirm, edit, or scrap — never as a fixed constraint. The user is always the authority on what stays. When building the output, **integrate** with the existing MOC rather than overwriting it. Preserve the user's voice (especially stance passages and journal entries) and add structure around it.

Group questions into clusters as noted in **§The Questions**. Wait for answers before proceeding. Don't generate the MOC mid-questionnaire.

### 2. Reflect back what you heard
Before building, give the user a short read-back: *"Here's what I'm taking from this — Topic: X. Stance: Y. You already know A, B, C. You want to know D, E, F. Cutting: not-W. Sound right?"*

**This is a hard gate. STOP HERE.** Do not proceed to build the MOC until the user explicitly says "go," "looks good," "proceed," "build it," or equivalent affirmation. Silence is not approval. A "yes" to a previous question is not approval. A "thanks" is not approval. If the user adds new context, corrections, or follow-up questions, integrate the changes and do another read-back. Wait for the explicit greenlight.

This step exists because a wrong-shaped MOC is harder to fix than a delayed one. The pause costs the user 30 seconds; skipping it costs them an unwanted artifact in their vault.

### 3. Pull the style guide
Invoke [[style-guide-MOC]] before drafting. The output must look and feel like the user's own MOC, not a generic outline.

### 4a. Build the MOC — integrate the user's words
Create the file at `{MOC Folder}/<Topic> MOC.md` (or wherever the user specifies). Apply the style-guide checklist:

1. Standard frontmatter, with `mapState: 🟨` and `rank:` left blank — **never add tags** (Vault Map rule)
2. Open with a **stance line** — not "This is a MOC about X"
3. Sibling-nav row if siblings exist
4. Annotated wikilinks, not bare ones — verify each link's target exists in the vault before adding it; no phantom links
5. **One** sectioning shape — chosen by the Sherpa from the topic's natural geometry (kitchen-side; never surfaced to the user)
6. Closing line — question, quote, or `Back to [[Maps]]`
7. AI-seeded banner: `> 🤖 #x/ai — Sherpa-extended (YYYY-MM-DD). A workbench, not a finished doc — mess it up.`

**Sibling-MOC discovery.** Even if the user named sibling MOCs in Q6, the Sherpa scans `{MOC Folder}` for plausible siblings on its own — same parent topic, similar shape, adjacent domain. Surface candidates to the user with one-line context each, and let them confirm which to wire into the sibling-nav callout. If none are obvious, skip the sibling-nav row.

**Italicize the user's own words.** When preserving the user's prose verbatim — stance passages, journal entries, key phrases pulled directly from their answers — wrap the text in italics (`*like this*`). This makes the user's voice visually distinct from the AI-added structure and makes the map feel like theirs at a glance. Headers, AI prose, and structural bullets stay in regular weight; the user's preserved sentences and quoted phrases get italics.

### 4b. Search the Vault for existing and relevant notes to link
While the next step is excellent to grab external information, this step is about searching the existing Vault, the existing Ideaverse, and surfacing relevant notes — ensuring they are linked to in the new MOC.

**Scan:** Use keywords and proper nouns drawn from the user's Q&A answers — names they mentioned, concepts they flagged, topics they said they already know. These are the highest-signal search terms because they came from the user, not the AI.

**Integrate, don't dump:** Don't create a standalone "Related Notes" section to pile links into. Weave found notes into the sections where they naturally belong — as an annotated bullet, a supporting link mid-sentence, or a "see also" line within the relevant section. A link lives where the reader would actually want it, not in a holding pen at the bottom.

**Never link to notes that don't exist.** Before adding a `[[wiki-link]]` in frontmatter or body text, verify the target note exists in the vault. No phantom links. If unsure, don't link it.

**Quality bar:** Only link a note if it genuinely adds context, not just because it's topically adjacent. A few well-placed links are worth more than a dozen that dilute the map. Aim for 3–7 vault links per MOC; surface more only if the topic is well-developed in the vault.

**Annotate every link** — `[[Note]] — one line on why it belongs here`, unless it is linked in prose, in which is the sentences are doing the work.

Cross-reference with related existing notes before moving to the AI terrain layer.

### 5. Add the AI's terrain layer IMPORTANT

**This is the half that makes the Sherpa a sherpa, not a stenographer.** After integrating the user's content, the Sherpa adds the layer the user couldn't have given themselves — the terrain beyond what they currently see:

- **Lineage and history.** Who shaped this domain? What eras matter? Sketch a rough timeline.
- **Adjacent figures.** People the user doesn't know yet but probably should — at least to recognize the names. Group by sub-genre or era.
- **Sub-genres and styles.** The branches of the topic the user may not know exist. List them.
- **Techniques and skills.** Practices, methods, exercises that define the territory.
- **Sources for referencing**: Online research papers, articles, primary sources.
- **Resources for learning.** Specific thinkers, authors, creators, books, courses, channels — proven entry points.
- **Concrete next steps.** Structured as three time horizons, each with a one-line rationale grounded in the user's Q&A answers:
	- **This week** — one or two immediate, low-stakes moves that fit Q3 (what they know) and Q5 (audience). Action-able in under an hour each.
	- **This month** — a medium-term thread that builds on this week's foothold. One paragraph of context.
	- **Longer arc** — a multi-month investment that aligns with Q9 (success criterion, if answered) or Q2 (why now). The horizon where mastery / fluency lives.
- **Questions to consider.** 3–5 generative questions the user did NOT raise during Q&A — outside-the-box prompts that open the terrain rather than close it. These are seeds for future thinking, not items to resolve now. Aim for questions that surface tensions, unexpected adjacencies, or assumptions worth examining. Format as a flat bulleted list; don't answer them.

**Annotate every entry briefly** with WHY it's there — especially relevance to the user's stated taste and aims. *Don't include things just because they're famous; include them because they map to the user's specific climb.*

**Don't fixate on a tiny part of the User's response.** If the user didn't provide too much detail for you to go on, it will be easy to fixate and drive that point into the ground. Be mindful of fixating and being hyper-repetitive. If repetition is happening excessively, ask yourself how to diversify or expand the edges of the topic.

**Aim for echolocation, not encyclopedia.** The map should give the user enough names and waypoints to start finding their way — not exhaustively cover the field. A good rule: 3–7 entries per terrain section, each with a one-line annotation that says "and here's why this matters to you."

If the user explicitly cuts a domain in Q7 (NOT in scope), respect the cut — but you can still surface adjacent terrain that's genuinely useful and note "out of scope, here for orientation only."

### 6. Formatting principles for Sherpa-built MOCs

- **Metaphors stay in the kitchen.** The five construction-side shape names (Importance Waterfall, Thematic Groupings, Constellation, Framework, Narrative) and any associated metaphors (climbing, terrain, stones, waterfalls, constellations) **MUST NOT** appear as headers, prefixes, or visible language in the output MOC. Use natural section names drawn from the topic itself — guitar language for a guitar MOC, bonsai language for a bonsai MOC. See [[style-guide-MOC]] for the full rule.
- **"Sherpa-suggested" inline markers ARE allowed** in section names (e.g., `## Sherpa-suggested next moves`, `## Sherpa-suggested figures to know`). They mark AI-added content distinctly from the user's own content. This is *attribution*, not metaphor, and the distinction matters: keep these inline tags; cut shape-name metaphors.
- **One callout maximum** — the sibling-nav at the top (e.g., `> [!music] [[Music MOC|Music]] | **[[Guitar MOC|Guitar]]** | ...`). Resist the urge to wrap every section in a callout. Callouts look pretty but make the MOC harder to edit and discourage the user from messing it up. *A workbench, not a finished doc.*
- **Indented bullet lists are the default.** Easy to add, remove, rearrange.
- **Headers for nesting** when bullets indent too deep. If you're past three levels of indentation, promote to a header.
- **Annotated wikilinks**, not bare ones — `[[Note]] — short context, why it's here`.
- **Bold-first term bullets** for scannable lists where the bolded part is the subject (chord names, gear items, glossary entries). See [[style-guide-MOC]] for the distinction from the AI bold-first-bullet tell.
- **The AI terrain layer is heavy on bullets and headers**, light on prose. Names + one-line annotations is the right density.

### 7. Place and open
Save to `{MOC Folder}`. Optionally open in Obsidian so the user can see it immediately (URL-encode the `{MOC Folder}` value):

```bash
open "obsidian://open?vault=Ideaverse&file={URL-encoded MOC Folder}%2F<URL-encoded-name>"
```

### 8. Hand off
Tell the user, in one or two sentences: what the map covers, what it deliberately doesn't, and the **first move** they could make to start climbing (e.g., "Open the *Standard Guitar Tuning* link — that's a stub. Make that note next.").

# Run discipline

Beta testing LYAI has improved this skill. (And the User should be ready to tweak every skill to their taste.) New rules include:

**Each topic is a clean slate.** Do not import context from prior Sherpa runs unless the user explicitly references them. If the user did a Sherpa on Topic A yesterday and a Sherpa on Topic B today, Topic B's output must not contain anything from Topic A — no references to Topic A's sources, films, books, or thinkers — unless the user explicitly says "and remember what I said about X." Memory bleed across runs corrupts the map.

**No negative-space justifications.** If you find yourself writing prose to explain why something doesn't apply to the topic — "Arrival is mostly relevant to your other research, but I'm including it here because…" — STOP. Delete the item entirely. Don't include AND apologize. The MOC has no place for items that need defending. If it earns a seat, give it a seat without commentary; if it doesn't, cut it. Sunk-cost completionism is corrosive to the workbench feel.

# Future modes (v2)

**Hypothesis-driven Sherpa.** Instead of "I want to learn X," the entry point becomes "I believe Y is true — help me map the evidence." Produces an opinionated, directed MOC for users who already have a stance and want the Sherpa to marshal the supporting and counter-supporting material around it. Different geometry from topic-mode (which is exploratory). Worth building once topic mode is stable.

# Proper Examples

**"run sherpa on learning guitar"** *(`Atlas/Maps/Guitar MOC.md` already existed from October 2024 — existing content surfaced as context for each question.)*

→ Sherpa reads the existing MOC, then asks the questions in standard form. For each question, the AI surfaces relevant 2024 content as context — the user can keep, refine, or replace.

→ User keeps the 2024 stance line (*"the guitar as another voice, direct access to the heart"*) and adds a 2026 "Why now" layer — post retreat, settled after big move, musicality also as a spiritual conduit. Audience expands beyond the self (play for family, friends, retreats). NOT in scope: types of guitars (resolved by the 2024 purchase), voice training (adjacent), theory beyond what helps playing. Long-arc time horizon. Compound success criterion: play for others + intuitive command + the spiritual side. **Shape: Sherpa picks → Constellation spine + Thematic Groupings nested in the terrain layer**, with a Narrative bookend (Stance / Why) and a Waterfall tail (the preserved buying-decision journal).

→ **Output:** `Atlas/Maps/Guitar MOC.md` extended (not replaced). Sections: *Stance · Where I Am Now · Fluency · Expression · People & Inspirations · Lineage & History · Resources · Gear · Out of Scope · Why · Buying Decision (October 2024)*. Topic-native section names — no metaphor prefixes from the construction-side vocabulary.

→ **AI terrain layer adds** what the user didn't mention but should know — folk/fingerstyle figures (Nick Drake, John Martyn, Bert Jansch), DADGAD lineage (Davey Graham → Bensusan → Hedges → McKee), blues lineage (Robert Johnson → SRV → Clapton), a rough timeline from late-1800s parlor guitars through 2010s fingerstyle, beginner-accessible songs that match the user's stated taste using chords they already know, JustinGuitar / Marty Music as resources beyond Paul Davids, and a direct seed for the user's own Q4 question *"What does it mean to have a style?"*

→ **Formatting:** one callout only (the music sibling-nav `[!music]` at the top). Everything else is indented bullets and headers. Bold-first term bullets for scannable lists. The user's preserved prose is italicized; AI structure is not.

→ **Hand-off:** *"The Lineage & History section is the emptiest — write 'What does it mean to have a style?' as your first companion note."*

# Improper Examples

**"sherpa me on quantum computing"** (with no "what I know" and no "what I don't know yet")
→ The user has no purchase on the topic. The Sherpa would build a generic Wikipedia outline — exactly the kind of "low-rank flat index of bare wikilinks" the style guide says NOT to make. Push back: *"What's pulling you toward this right now? Even a fuzzy answer helps."*

**"sherpa me on my book"** (when the book MOC already exists with rich content)
→ Wrong tool. Open the existing MOC and refine directly. The Sherpa is for blank canvases or stub MOCs that still need most of the climb mapped — not for well-developed maps.

**Firing all questions in one wall of text**
→ Overwhelm. The user shuts down before answering #3. Always cluster.

---

Back to [[Sherpa System]] 
