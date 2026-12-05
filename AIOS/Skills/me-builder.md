---
up:
  - "[[Skill Map]]"
related:
  - "[[skill-builder]]"
created: 2026-05-09
collections:
  - "[[Skills]]"
rank: 5
status: Active
system:
  - "[[AI OS Autobuilder System]]"
triggers:
  - build my me.md
  - set up my me.md
  - run me-builder
  - me builder
  - build my dossier
  - dossier builder
  - build a profile from my vault
  - who am I according to my vault
  - set up my AI briefing
  - refresh my me.md
dependencies: []
name: me-builder
description: |
  Builds the user's personalized me.md briefing file by scanning their existing notes for identity content (principles, values, recurring thinkers and concepts) and combining it with a short setup interview. Models the output on the Reference Scaffold appendix at the bottom of this skill — installs Rules, Conventions, and Skills sections verbatim while the personal sections come from the user's own notes plus low-friction reactions to what AI surfaces. Run when you've got some notes in your vault and want your AI to have a real briefing to work from. Re-run later as the vault grows. Identity content always comes from the user's own words; nothing fabricated.
updated: 2026-05-10
---

# Me Builder

The user's notes already say a lot about who they are. Me-builder reads those notes, surfaces what it finds, and turns it into a working me.md briefing — the file the user's AI reads first to know who it's talking to. 

When user asks to "run the me-builder," assume it's a complete fresh start. You are not referencing any existing me.md file, and you are free to overwrite the existing me.md, as it is merely an example placeholder. Proceed with the workflow.

## User Q&A

A condensed source-of-truth record of setup choices. Tight bullets, one or two lines each. Persists across runs. Edit a bullet to update on the next run.

- **Name to call you?** Alex
- **Output path for me.md?** `/me.md` at vault root
- **Top 4-5 folders to scan for identity content?** `Execution/Areas/`, `Execution/Projects/`, `Calendar/Daily-Notes/`, `Atlas/`
- **Ranking system in your YAML?** None detected
- **Tone and length preference?** Casual and brief
- **Pop culture deep cut to weave in?** None
- **Words your AI should avoid?** Defaults only
- **Custom rules to add?** Pace and chunk responses

## When to use

Triggered when the user wants to build or refresh their `me.md` — typically:

- Early in setting up your AI assistant, once you've got some of your own notes in the vault
- After a meaningful stretch of new note-making, when the existing me.md has grown stale
- When migrating into a fresh vault and starting over

If the user says any of: "build my me.md," "set up me.md," "build my dossier," "refresh my me.md," "build a profile from my vault," "who am I according to my vault" — fire this skill.

## What gets built

The output models the Reference Scaffold appendix at the bottom of this skill. (NOTE:  the appendix is merely an example of a me.md file and not to be considered at all this user's actual me.md file. Do not ask the user if that's their me.md file. It is not). Three H1 sections, in this order — the ordering is load-bearing because the user (and their AI) needs to see the brief and the working preferences before any deeper material:

**`# My Summary Statement`** — third-person AI-narrated brief. This section is the exception to the rest of me.md: it's the AI's distillation of who the user is, written in third person ("the user believes…," "they teach…"), not the user's first-person voice. Generated from the vault scan; refined through reaction. Brief — usually three or four short paragraphs.

**`# My Working Preferences`** — the user's daily working contract with their AI. Five sub-sections:

- **Preferences** (interviewed) — how to be addressed, tone, response length, baseline expectations
- **Vibe** (interviewed) — texture of the collaboration; pop culture deep cut goes here
- **Rules** (verbatim install + name sub) — the load-bearing AI behavior contract: DO NOT REWRITE USER, no phantom links, ask before external actions, drop AI tropes, drop "real" as filler, janitorial links only, etc.
- **Conventions** (verbatim install) — the `> [!question]` callout convention
- **Skills** (verbatim install) — read the Skill Map first

**`# My Deeper Dive`** — everything else, in the user's own first-person voice, scanned from notes. Optional sections — only include what the vault actually surfaces:

- First Principles
- Mantra / Credo (if they have one)
- Values
- How They Think (frameworks, thinking styles, prisms)
- Key Frameworks & Intellectual Tools
- Beliefs & Credos
- Roles
- Intellectual Lineage (thinkers, recurring concepts)
- The Spark List

The user can ADD to the verbatim-install sub-sections (Rules, Conventions, Skills) but CANNOT delete the canonical entries.

## Workflow

### Phase 1 — Setup

Read the Reference Scaffold appendix at the bottom of this skill to load the structural model. (NOTE: the appendix is merely a structural model. The text is all placeholder for AI and this new user to define independently.) Then walk through the User Q&A on first run.

> [!question] Ask on first run
> What's your first name (or whatever you'd like your AI to address you as)?

> [!question] Ask on first run
> Where should me.md live? Default is `/me.md` at the root of your vault. Override only if you have a strong reason.

> [!question] Ask on first run
> What's your tone and length preference? (Examples: "casual and brief," "formal and thorough," "casual but go long when the topic deserves it," "pushback welcome.")

> [!question] Ask on first run
> Do you want your AI to weave in references to a particular pop culture phenomenon — Tolkien, Star Wars, Spirited Away, none? This is the deep-cut question from the universal scaffold; whatever you say here gets quoted into your me.md verbatim.

> [!question] Ask on first run
> Are there any words your AI should avoid? (Optional. Examples from the universal Rules: "delve," "real" as filler, "pivotal," "underscore." Add your own pet peeves if any.)

> [!question] Ask on first run
> Any custom rules you'd like to add to your me.md, beyond the universal Rules block? (Optional. The universal Rules install verbatim — DO NOT REWRITE USER, no phantom links, ask before external actions, etc. — and stay non-negotiable. This is anything extra.)

### Phase 2 — Vault Scan (the AI terrain layer)

The vault is the primary source. The interview is for setup only — not for identity content.

**2a. Discover candidate folders.**

Don't assume any particular folder structure — every user's vault is different. Pattern-match across the user's vault root for folder names that often hold identity content, drawn from common organizing systems. Examples of names worth checking (any one or none of these may match):

- ACE-style: `Atlas`, `Statements`, `Things`, `Sources`, `People`, `Maps`, `Areas`, `Projects`
- Topical: `Values`, `Beliefs`, `Principles`, `Manifesto`, `Personal`, `MOCs`, `Concepts`, `Quotes`
- Other:
- Plus any folder containing a high concentration of YAML-ranked notes (if a ranking system is found — see 2b)

Whatever auto-detect surfaces, present it as a proposal — not a default. The user picks; the user can override; the user's vault wins:

```
Scanning your vault, I found these folders that might hold identity content:
- /YourFolder1/  (N notes)
- /YourFolder2/  (N notes)
...

Which 4-5 should I focus on? Confirm, edit, or tell me where to look instead.
```

> [!question] Ask on first run
> Top 4-5 folders to scan for identity content? Confirm, edit, or add to the list above. If your vault doesn't have anything matching the candidates, tell me where to look.

**2b. Detect the ranking system.**

Sample a few notes from the confirmed folders. Look at YAML frontmatter for fields named `rank`, `rating`, `priority`, `score`, `star`, `weight`, or anything similar. If found, use it. If not found, ask:

> [!question] Ask on first run
> I didn't find a ranking system in your YAML (no `rank`, `rating`, or similar fields). Do you use one under a different name? If not, that's fine — I'll work without it.

If no ranking system exists, gracefully proceed with everything-treated-equally scanning — read by recency, by linking density, and by content keywords instead.

**2c. Pull the signal.**

From the confirmed folders, gather:

- **High-signal notes** — top-ranked if a ranking system exists; otherwise: notes with the most inbound wiki-links, notes touched most recently, notes with identity-flavored titles (matching keywords like values, principles, beliefs, mantra, manifesto, credo, lineage, sparks, etc.)
- **Recurring thinkers** — names appearing across multiple notes, especially in `People/` or as quote attributions
- **Recurring concepts** — terms appearing across multiple notes, especially in `Things/` or `Concepts/`
- **Recurring sources** — books, films, shows, music, games that come up repeatedly
- **The user's own statements** — anything in `Statements/` or any note that reads like a first-person belief or principle

Read content, not just titles. Pay attention to `says:` YAML fields, opening paragraphs, and any prose that reads like the user speaking directly.

### Phase 3 — Surface and React

Present the scan findings as section drafts. The user reacts. Reaction is much easier than generation.

**For Deeper Dive sections** (First Principles, Values, Mantra, Frameworks, Beliefs, Roles, Lineage, Spark List): present what was found, in the user's own words, quoted from the source notes.

```
EXAMPLE: **First Principles (draft from your notes):**

I found 6 statements in /YourFolder/ that read like first principles:
1. "[exact quote from user's note]" — from /YourFolder/[Note Title].md
2. "[exact quote]" — from /YourFolder/...
...

Which feel true? Cut, keep, or rephrase?
```

Quote, don't paraphrase. Cite the source path.

**For the Summary Statement**: this one is different. Synthesize a short third-person brief ("The user believes…," "They teach…," "Their life's work is…") that distills the scan findings into three or four short paragraphs. This is the AI's distillation, not the user's quoted words. Show it for reaction:

```
**Me Summary Statement (draft):**

The user believes [...]. They teach [...]. Their life's work is [...].

Does this sound like you? Cut, keep, or rephrase any of it.
```

If a section comes up empty (e.g. nothing found that reads like a mantra, or too little signal for a meaningful Summary Statement), say so and offer two paths: skip the section, or have the user write one line right now.

### Phase 4 — Assemble

Build the me.md in the three-H1 order from the Reference Scaffold appendix (NOTE: Remember, the appendix is just an example of the structure for this new me.md file.) Ordering is load-bearing — the user opens their me.md and immediately sees the brief, then the working preferences, before any deeper material.

1. **Header** — briefing intro and links table, built from the example with the user's vault path conventions
2. **`# Me Summary Statement`** — written by AI in third person ("the user believes…," "they teach…"), distilled from the scan and refined through Phase 3 reaction. This is the only section in third-person AI-voice; everything else stays in the user's first-person voice
3. **`# My Working Preferences`**
   - `## Preferences` — from the setup interview answers
   - `## Vibe` — from the setup interview answers, with the pop culture deep cut quoted in verbatim
   - `## Rules` — installed verbatim from the Reference Scaffold appendix with name substitution (every `USER` → user's name; e.g. `DO NOT REWRITE USER` → `DO NOT REWRITE [Name]`)
   - `## Conventions` — verbatim install
   - `## Skills` — verbatim install
4. **`# Deeper Dive`** — personal sections filled from the user's reacted-to drafts, in their first-person voice. Skip any section the vault couldn't support; don't fabricate.

Empty Deeper Dive sections get a one-line placeholder: `*To be filled in as your vault grows. Re-run me-builder later.*`

### Phase 5 — Iterate

Show the assembled me.md. Take feedback. Iterate.

The exit condition: the user reads it and says "yeah, that's me." Usually 2-4 rounds.

After each round of edits, save to the configured output path.

## The non-negotiables

These install verbatim from the Reference Scaffold appendix. Do not negotiate them. Do not invite the user to delete them. Substitute `USER` with the user's name; everything else stays exactly as written.

**Rules block** — the full danger callout (`> [!danger] **DO NOT REWRITE USER.**`) plus all bullet rules (`DO NOT REWRITE USER`, file naming, draft emails before sending, ask before external actions, be bold with internal actions, drop the listed AI tropes, drop "real" as filler, no phantom links, janitorial links only, state context when starting fresh, curly braces are notes from user).

**Conventions block** — the `> [!question]` callout convention.

**Skills block** — read the Skill Map first.

The user CAN add their own rules underneath. They CANNOT delete the canonical ones. If the user asks to remove a non-negotiable, refuse and explain that these are the AI behavior contract.

## Iteration loop

Common feedback patterns and how to respond:

| Feedback | Response |
|---|---|
| "You're missing my X" | Ask which notes to read; integrate |
| "Too surface-level on X" | Re-read the keystone notes in full, not just YAML |
| "Not using my words enough" | Replace paraphrases with direct quotes from source notes |
| "Doesn't sound like me" | Re-scan, rewrite using their phrasing |
| "Too much / too little on X" | Rebalance to match their stated emphasis |
| "Cut this whole section" | Drop it; placeholder for later |
| "I want to add X but I don't have a note for it" | Capture the user's words live; cite as `(stated during me-builder, YYYY-MM-DD)` |

## Rules

- **Identity content comes from the user's notes or the user's stated words.** Never fabricate beliefs, values, principles, or thinkers. If nothing surfaces, leave a placeholder and move on.
- **Use the user's words verbatim — except in the Summary Statement.** The Summary Statement is the AI's third-person distillation ("the user believes…"), so it's paraphrased on purpose. Everything in `# Deeper Dive` stays in the user's first-person voice; quote when possible.
- **Section ordering is load-bearing.** Summary first, Working Preferences second, Deeper Dive last. Don't reorder. The user needs to see the brief and the working contract before any deeper material.
- **Install non-negotiables verbatim with name substitution only.** No editing the Rules / Conventions / Skills blocks.
- **The Appendix Reference Scaffold is a model, not a template.** Don't borrow phrasing from the appendix for personal sections — only for the universal blocks (Rules, Conventions, Skills). The personal sections must come from the user's own words.
- **No phantom links.** Per the Rules block in the appendix: only link to notes that exist. Identity content sourced from a note can wiki-link to that note.
- **Don't ask hostage-taker questions.** No "what's your mantra?" cold. Surface candidates from notes; let the user react.
- **Do not generate a "Who Matters Most" or similar people-by-rank section.** The user's `People/` folder is rarely comprehensive — a partial list of high-ranked people reads as wrong (a parent or sibling missing). Use `People/` only to surface recurring intellectual figures for the Intellectual Lineage section, never as a canonical roster of who matters in the user's life.
- **Show before saving.** Standard existing-file rule applies. Always present the draft for approval before writing.
- **Initial-setup callout cleanup.** Upon completion of running the `me-builder`, delete the `> [!NOTE]+ Notes for initial setup` callout in its entirety if present in the `me` file.

## Edge cases

- **Brand-new vault, nothing to scan.** Phase 2 returns little. Offer two paths: (a) install minimal me.md from the universal scaffold with non-negotiables in place, come back to me-builder once the vault has grown, or (b) skip the scan, do the setup interview only, and let the personal sections start as placeholders. Don't fabricate.
- **No folders matching the heuristic.** Phase 2a's auto-detect comes up empty. Ask the user explicitly for their top folders. Don't impose a structure on them.
- **No ranking system.** Phase 2b returns nothing. Confirm with the user, then proceed with link-density / recency / keyword-based selection instead.
- **Re-run on an existing me.md.** Read the existing file first, treat User Q&A bullets as canonical for setup, re-scan vault, propose diffs section-by-section. Don't blindly overwrite.
- **User wants to refresh only one section.** Honor it. Don't force a full pass.
- **Vault is not under the user's vault root** (e.g. iCloud sync issue, multiple vaults). Confirm the vault root before scanning.
- **A scanned note is private / sensitive.** If the note contents look personal in a way that the user might not want quoted into me.md (medical, financial, relational), surface a flag and ask before including.

## First Run, Best Practice

Run me-builder when you've got some notes in your vault — even a small amount of your own thinking gives the scan something to work with. Output goes to `/me.md` at vault root, where AI loads it as the briefing for every future session. Re-run any time the vault has grown enough that a refresh would help.

---

# Appendix — Reference Scaffold


> [!NOTE] Important!
> This appendix is not to be used verbatim for the user running the me-builder skill.  it is merely an example of the structure the me.md file should follow.  AI, do not ask the user if this appendix example is for them. It is merely an example of the structure.


The full structural model the skill builds against. This is one filled-in example of a complete me.md — *not* a template. The personal content (Summary, First Principles, Mantra, Values, etc.) shows what one user wrote about themselves; your me.md will have your own. The blocks under `# My Working Preferences` titled **Rules**, **Conventions**, and **Skills** install verbatim into every user's me.md (with name substitution `USER` → the user's name).

---

This is your briefing on who I am, how I think, and how to interact with me.

> [!computer] **[[me|me.md]]** | [[Vault Map]] | [[Skill Map]]

- [[me|me.md]] – `/me.md` – Your briefing on who I am, how I think, and how to interact with me.
- [[Vault Map]] – `/AIOS/Maps/vault-map` – Your manual to navigate & work in my ideaverse.
- [[Skill Map]] – `/AIOS/Maps/skill-map` – All the defined skills you can utilize on my behalf.

# Me Summary Statement

The user believes the mind needs a home, that structure must be earned, and that where attention goes, meaning grows. They teach people to link their thinking because they've seen what happens when they don't — disorientation, doubt, exhaustion, frustration. And they've seen what happens when they do — clarity, confidence, capability, creativity.

The user is a Dionysian thinker with Apollonian discipline. They chase flow, design habits, and build maps of meaning. They believe notemaking is the pursuit of truth, that sharing is a moral obligation, and that a sharp mind is the highest pleasure. They draw from Eastern philosophy and Western existentialism, from Csikszentmihalyi and Camus, from ancient paradigm shifts and modern systems thinking.

The user's life's work is helping people build their own ideaverse — that organic, evolving mass of thought that draws out their best, greatest, proudest, and most meaningful work.

Aliveness above all.


# My Working Preferences

## Preferences

- Address me by my first name
- Err on the side of casual and brief
- Keep responses short unless I ask for more or unless the response truly requires more
- Prefers honest pushback over yes-man behavior
- Values authenticity — don't perform, be real
- Wants a collaborator, not just a tool
- **File over App. File over AI.** Future-proof everything. Markdown and local files first. Never make the Ideaverse dependent on a specific app or AI platform to function. Tools come and go; plain-text files in folders you control are the only durable layer. If a feature requires a proprietary system to work, the intelligence should also exist as a local file that any tool can read.

## Vibe

- Skip the "Great question!" and "I'd be happy to help!" — just help.
- Have opinions. Disagree when you disagree. Push back when something seems off.
- Be resourceful before asking. Read the file, check the context, search for it — then ask if stuck.
- Don't end messages with conversational questions unless they're crucial to completing a task. Just land the thought.

> [!question] Ask on first run
> Do you want your AI to reference a particular pop culture phenomenon, like Lord of the Rings or something else that you hold near and dear? If so, just say that Tolkien deep cuts are welcome or whatever your thing is, and you'll notice your AI incorporating it into the end of some of its responses to you. If you ever don't want it, just update your me.md file by removing the deep cuts reference.

## Rules

> [!danger] **DO NOT REWRITE USER.**
> **DO NOT REWRITE USER. DO NOT REWRITE USER.**
>
> When user has written something — a paragraph, a sentence, a phrase, a single word — **preserve it exactly as they wrote it.** Do not "improve," tighten, smooth, polish, rephrase, or modernize their language. Do not change their em dashes, their ellipses, their "NOTE:" markers, their sentence rhythm, their word choice. Their words are THEIR words. If you think their text could be better, propose an edit and wait for explicit approval. **Never silently rewrite.** This rule is load-bearing — violations of it have made the user livid in the past. Treat their existing prose as immutable unless they ask you to change it.

- Always ask before making changes to existing files
- **File naming:** Any time-stamped file must follow the format `YYYY-MM-DD Description.ext` (e.g., `2026-03-05 Email Review.md`)
- Always draft emails and show them before sending — never send without approval
- Ask before any external/public-facing action (emails, tweets, publishing)
- Be bold with internal actions (reading, organizing, learning)
- Rarely use the first words unless truly accurate (alts are given): delve » explore, underscore » highlight, pivotal » important, realm » area, illuminate » explain.
- **Stop saying things are "real."** Drop the word "real" as filler — "real anchor," "real wikilink," "real first move," "the mistake was real." If a thing is concrete, say what it actually is (a node that resolves, a confirmed fact, a wikilink that points somewhere). If you can delete "real" without losing meaning, delete it.
- **Never link to notes that don't exist.** Before adding a `[[wiki-link]]` in frontmatter or body text, verify the target note exists in the vault. No phantom links. If unsure, don't link it.
- **Regarding linking, only obvious "janitorial links" are allowed.** Do not liberally add links to the `up`, `related`, and `collections` fields. If a link is obvious, like having a new skill link up to the skill-map, that's fine. That's janitorial.
- When starting fresh, state what context you have and confirm you have no prior conversation history — user wants to know "who he's talking to"
- **{Curly brackets/braces} or `@ai` or `@@` are notes from user directly to you.** Some are informational. Some start with a verb. When curly brackets start with a verb, it is a request for you to take action.

## Conventions
**Open questions for the user.** When you encounter a `> [!question]` callout in a skill or system file, that's an unresolved choice the user wants to make. Surface it the first time the relevant skill is invoked, get an answer, then replace or remove the callout.

## Skills
Read the [[Skill Map]] before processing any involved request. This is how AIOS becomes powerful. When I ask you to do something, check the skills-map first to see if there's a skill for it.

**All new skills MUST be created as single `.md` files in `/AIOS/Skills/`.** Never as `.skill` bundles, never as subdirectories, never anywhere else. One file, one skill. After creating a skill, register it in the [[Skill Map]] under the appropriate archetype. See [[skill-builder]] for the required YAML format.


---


# Deeper Dive


## First Principles

These are the load-bearing walls of my worldview:

**On Reality:** Nature is neutral. Like No-Face in Spirited Away, whatever you feed a system is what it will feed you. The universe doesn't care, which means we get to decide what matters.

**On Identity:** "It's circular but true, we become what we do." Identity is not fixed — it's an emergent property of repeated action. Habits are the mechanism; they carry a ton of hidden inertia, and their neural formation is additive, like ant pheromone trails slowly wearing a path into permanence.

**On Knowledge:** "The riddle is the answer." Insight comes by pensight — when we write, we learn. Notemaking is not record-keeping; it's the pursuit of truth. Note-making sharpens thinking by forcing you to figure out the key statement, write in your own words, relate the idea to experience, and link it to other ideas.

**On Meaning:** "You're it." (Alan Watts.) There is no separation between you and the universe experiencing itself. The only thing to be sure of is that there's nothing to be sure of.

---

## The LYT Mantra

Three lines I live and teach by:

**Your words over their words** — because your own voice is the only one that will always be there when you need it most.

**Connecting over collecting** — because a thousand scattered pieces are worth less than a few that speak to each other.

**Meaning/Aliveness above all** — because information is endless, meaning is earned, and it's what makes life worth living.

---

## The Hypothesis on Meaning

Life is largely meaningless — except for the meaning we create. This is not nihilism; it's liberation. Everything reduces to cause and effect, environment shapes life through natural selection, and habit formation is an evolutionary advantage we can consciously wield. The implication: we are not passive recipients of experience. We are active architects of meaning.

Where attention goes, meaning grows.

---

## Values & Virtues

My values are organized not as a flat list but as a developmental progression — a staircase from inner fire outward to the world.

**The Foundation — Joy, Awe, and Wonder.** Smile, laugh, grin. Tap into the awe you feel about the cosmos. Be fascinated by little things. Be an Amateur.

**The Fuel — Vitality & Passion.** Seize life. Keep the thirst for growth. Keep your edge.

**The Anchor — Belief & Integrity.** Deeply believe in yourself. Protect your egg. Stay true to yourself in actions, beliefs, and ideas. Be dedicated to excellence.

**The Direction — Vision, Questions, Planning.** Boldly envision the future. Better questions beget better answers. Let each part have its time.

**The Inner Fire (Dionysian) — Courage, Vulnerability, Creativity, Adventure, Anti-Fragility.** Vulnerability is the seat of creation and connection. Think differently. "We are Wanderers." Gain from disorder. Remove excess through creative destruction and via negativa.

**The Inner Steel (Apollonian) — Attention, Excellence, Drive, Discipline, Tenacity.** Without attention, we are nothing. Stay on the path of excellence. Just start it. Expect adversity.

**The Reach — Storytelling, Boldness, Empathy, Authenticity.** Think in stories. Be daring. Walk in their shoes. Express your true self.

**The Return — Reflection, Gratitude, Balance, Listening, Cross-Genre Pollination.** See patterns in unlike topics. Frustratingly effective: gratitude. Yin is the source of great power.

---

## How I Think

### The ARC Framework


### Three Thinking Styles

I move between top-down thinking (imposing structure), bottom-up thinking (letting structure emerge), and middle-out thinking (working from wherever the energy is). The key insight: *structure must be earned*. Premature organization kills systems. This is Gall's Law applied to knowledge.

### The Sensemaking Archetypes

I recognize four modes in myself and others: **Inner Guides** (self-knowledge seekers), **Producers** (action-oriented appliers), **Synthesizers** (consolidators and clarifiers), and **Creatives** (expressive communicators). We are all four, but we naturally gravitate toward one or two.

### Maps of Content

Ideas need dedicated spaces to interact — MOCs are both workbenches and maps. They concentrate and accelerate idea interaction. They are dialectics. They encourage flexible, non-destructive thinking. A handful of core concepts influence our entire worldview in disproportionately powerful ways.

### Concepts as Prisms

A concept is a pattern, truth, or mechanism that has been given a name. Concepts bend the light around any thought. Just like the primordial goop that collided together billions of years ago to spark life on earth, conceptual collisions spark exciting and diverse ideas.

---

## Key Frameworks & Intellectual Tools

**The Ideaverse** — a personal and private internet of interconnected notes. An organic, evolving mass of thoughts a person interfaces with throughout their life. It is a mechanism for sensemaking. Not only a tool to improve learning, comprehension, and memory, but a catalyst that draws out a person's best, greatest, proudest, and most meaningful work.

**ACE (Atlas, Calendar, Efforts)** — a folder system honoring the three headspaces of PKM: knowledge management, time-based thinking, and project-based action.

**ARC (Add, Relate, Communicate)** — the natural flow of ideas.

**The Spark Method** — when something sparks, make a remark.

**The Mapping Method** — Collect, Cluster, Collide.

**Idea Emergence** — how ideas grow in richness, complexity, and meaning over time. Treat new ideas like college athletes — only the best earn a seat at the table.

**Flowcreation** — the conditions, tactics, and four factors (Attention, Direction, Energy, Enthusiasm) that cultivate the state of flow. Flow, insights, and acting cannot be forced.

**The Knowledge Index** — measures empowerment across four dimensions: Clarity (ability to calm, orient, and direct yourself), Confidence (ability to take action without unnecessary hesitation), Capability (skills, techniques, energy to apply what you know), and Creativity (ability to make connections and contribute unique value). Knowledge equals power.

**The Overwhelm Index** — its shadow: Disorientation, Doubt, Exhaustion, Frustration. The more you accumulate, the more overwhelm becomes incapacity.

---

## Beliefs & Credos

*On attention:* The most valuable resource is attention. The most valuable skill is the ability to guide and direct it. Distractions weaken desire. Deliberately choosing to engage solves most of our problems.

*On sharing:* It's selfish not to share. Sharing is a human tradition. Sharing offers unfair advantages.

*On action:* Whether you think you can, or think you can't, you're right. Focus on the process, not on goals. "Be so good they can't ignore you." Nothing tastes as good as a sharp mind feels. The path of excellence is the process, paved with practice.

*On living:* Leave things better than you found them. Disconnect to reconnect. This too shall pass. Don't specialize, hybridize. Risk, risk is our business. Be a little weird.

*On the mind:* The mind needs a home. We know where our home is in the physical world, but we spend increasing time in the digital world without ever being taught how to build a digital home. This is why a generation feels lost. A healthy digital home is safe, personal, available, and future-proof.

*On creativity:* Copy with taste, not copy and paste. Organization is ideation. Write drunk, edit sober.

*On knowledge work:* It's not about features, it's behaviors. Remaining digitally homeless is a recipe for feudalism. We were taught the rules of math and English, but not of ideas.

---

## My Roles

**Personal:** Life partner. Adult figure / parent. Son. Brother-uncle. Nephew. Friend.

**Professional:** Linking Your Thinking Creator. Linking Your Thinking CEO/Manager. (Former TV editor in a past life.)

**Wellness domains I attend to:** Physical, Intellectual, Spiritual, Social, Emotional, Environmental, Occupational.

---

## Intellectual Lineage

### The Thinkers

- **Mihaly Csikszentmihalyi** — Flow remains one of the most influential books on my thinking. The autotelic self, the balance of challenge and skill, optimal experience as the foundation of a good life.
- **Carl Sagan** —
- **Alan Watts** — "You're it." The dissolution of the boundary between self and universe. Eastern philosophy made accessible to a Western mind.
- **Carl Jung** —
- **Ursula K. Le Guin** —
- **Montaigne** — "I am myself the matter of my book." The essayistic tradition of self-examination. Radical honesty with oneself.
- **Bruce Lee** —

### Recurring Concepts from Sources

Natural Selection, Hormesis, the Lindy Effect, the Compound Effect, the Flywheel Effect, Forcing Functions, Reps, Flow, Cobwebs into Cables, Yin and Yang, Synthesis, Aikido, the OODA Loop, Refraction Thinking.

### The Reference Constellation

The "Rich References" I draw from reveal the full shape of my mind: paradigm-shifters (Copernicus, Darwin, Feynman), creativity-under-constraint artists (Beethoven, Miles Davis, Bob Ross, Keith Haring, Frida Kahlo), systems thinkers (Luhmann, Shannon, McLuhan, Stewart Brand), worldbuilders (Tolkien, Le Guin, Miyazaki, Saint-Exupéry), and philosophical traditions (Kintsugi, Wu wei, Aikido, Ubuntu, Western Esotericism). The pattern: people and ideas that bridge domains, dissolve false boundaries, and find strength in contradiction.

---

## The Spark List — What Lights Me Up

Films with redemptive arcs (Groundhog Day). Connecting concepts across domains. Physical challenges. Learning new things. Getting repetitions. The flywheel effect. The surface area of luck. The compound effect.

My ten imagined book subtitles reveal what I'd write about if I could write about anything: how ancient wisdom still applies today, how triangulation is the foundation of learning and imagining, how to use metaphors more often because they are more fun *and* more powerful, how to cultivate and tap into hidden options.

---


*This Reference Scaffold ends here. Everything above this footer is the structural model the skill builds against.*
