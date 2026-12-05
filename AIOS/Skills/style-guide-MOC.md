---
up:
  - "[[Skill Map]]"
related:
  - "[[sherpa]]"
created: 2026-05-06
collections:
  - "[[Skills]]"
rank: 4.5
status: Active
system:
  - "[[Sherpa System]]"
triggers:
  - show me the MOC style guide
  - what does a good MOC look like
  - how should this MOC look
  - check this MOC against the style guide
  - make this MOC feel like one of mine
dependencies: []
name: style-guide-MOC
description: Reference skill — describes what a well-shaped Map of Content looks like for the user. Invoke this whenever an MOC is being built (Sherpa System) or audited, so the output looks and feels like one of the user's own, not a generic outline.
updated: 2026-05-10
---

# MOC Style Guide

A style guide for what a **well-shaped MOC** looks like for the user. Distilled from 15 of LYT's founder's highest-ranked maps of content. 

**Use this skill** as a reference whenever you're building or auditing an MOC for the user. The output should look and feel like one of theirs — not a generic outline. This skill is the canonical style guide; invoked by [[sherpa]].

> [!NOTE] What is a MOC?
> 
> A Map of Content is a note that links to other notes. It's a dedicated thinking space — not a static index, but a place where ideas collect, cluster, and collide. MOCs are **non-destructive**: they don't move or modify existing notes, they just link to them. They can be trashed later if they don't serve you.
> 
> MOCs are powerful because they:
> 
> - Surface forgotten/buried ideas back to you
> - Create new connections between existing notes
> - Provide a single view across scattered thoughts
> - Can serve as a launchpad for writing, projects, or exploration

# What an MOC has

## Consistent frontmatter
Every healthy MOC has the same skeleton:

```yaml
---
up:
related:
created: YYYY-MM-DD
collections:
  - "[[Maps]]"
rank: <1.0–5.3>
---
```

Stub MOCs skip the `rank`.

## A first line that reframes the room
The best MOCs almost always open with a short line that **sets the stance**, not a description of contents. 

> [!example] Examples from LYT:
> 
> - *"Your launchpad and home base. That's here. That's home."* (Home)
> - *"How can I be my best self & lead my best life?"* (Life Compass)
> - *"It's time to give 'thinking' the space it deserves."* (Thinking Map)
> - *"A concept is a pattern, truth, or mechanism that has been given a name."* (Concepts Map)

Pattern: a sentence that **invites the user into a posture** before the content arrives. Lower-ranked MOCs skip this and feel transactional.

## Voice = second-person + inline wikilinks + opinions
Users writes to themselves as "you." [[Wiki-links]] can be woven inline through prose, not always buried in lists. Asides ("I'm not sure how to tighten this up without losing key phrases I really like"), self-talk, and dated journal stamps all show up. The MOC has a **person** in it.

## Sibling navigation, "wayfinders" row near the top
Top MOCs declare their family. Examples:

```
> [!home] [[Home]] | [[Home Pro|Pro]] | [[Home Base|Base]] | **[[Home Neutron|Neutron]]**

> [!trees] [[Plant]] | [[Cultivate]] | [[Question]] | [[Repot]] | [[Revitalize]] | [[Revisit]] — [[Architect]] ⤴️
```

The current map is **bolded**. Pipe-separated. Wrapped in a themed callout with a custom icon. Quick-orient device.

That is the only callout that you should use in an MOC.  Callouts, by nature, are difficult to edit, and the Sherpa must allow for the text to be easily editable.

## Brief contextual annotations beat bare links
A pattern the top MOCs follow:

```
[[Note Name]] — short context, why it's here
[[Note Name]]: Short context, why it's here
[[Note Name]]. Short context, why it's here
```

The lowest-effort MOCs (AI MOC, Physical Training MOC) are 1–3 bare wikilinks with no surrounding voice. They feel like seeds, not maps. 

## Bold-first term bullets are good 
(While this is an AI "tell" flagged in `style-guide-writing-AI`, it's actually useful here for scannability, so therefore it's allowed and encouraged.)

For scannable lists in MOCs, the bold-first-term pattern is encouraged. Using an example of a Learn the Guitar MOC, these might be: chord names, technique labels, gear items, song titles, glossary entries:

```
- **E minor** — favorite. Simple. The friendly first.
- **Yamaha CSF-TA Parlor** — purchased late October 2024.
- **DADGAD (D-A-D-G-A-D)** — open-string drone tuning.
```

The bolded part is the *subject* of the bullet — the thing being defined. The em dash separates it from a brief description. This is glossary-style, easy to scan, and reads naturally. Use bold-first when the term IS the content. Don't use it to dress up generic prose with category headers.

So now let's talk about what makes an MOC come alive. It's largely by the shapes that give them meaning...

## Archetypical MOC shapes (focused on meaning)
Sections are organized by **meaning**, not by vault folder. Common shapes:

- **The Importance Waterfall** — (reference [[Habits Map (example)]])
- **Thematic Groupings** — (reference [[Life Compass (example)]])
- **The Constellation** — (reference [[My Values & Virtues (example)]])
- **The Framework** — (reference [[What is the Lure of the Ring (example)]])
- **The Narrative** — (reference [[Concepts Map (example)]])

An MOC may have one dominant shape, but is often a blend. A common pairing — Thematic Groupings primary, with The Framework as a second view that slots the same notes into a parent project's structure. Two views, one map.

> [!warning] **Metaphors stay in the kitchen, not on the plate.**
> 
> These five shape names are *construction-side* architecture — they help the assistant decide how to organize the MOC during the build. They **should not and do not** appear as headers, prefixes, callouts, or visible language in the finished output. The MOC the user reads should use natural section names drawn from the topic itself, not from this style guide's vocabulary.
> 
> *Wrong:* `# The Climb — Fluency`, `# Stone 1 — Where I Am`, `# The Terrain — People & Inspirations`.
> *Right:* `# Fluency`, `# Where I Am`, `# People & Inspirations`.
> 
> A guitar MOC uses guitar language. A bonsai MOC uses bonsai language. A pricing-strategy MOC uses pricing language. The Sherpa's metaphors (climbing, terrain, stones, waterfalls, constellations) help the assistant *think*, but they get filtered out before the user sees the file. Don't mix metaphors that have nothing to do with the topic into the topic's own map.
> 
> That said, it's okay to use a few inline "Sherpa-suggested" phrases like "Sherpa-suggested figures to know"

### The Importance Waterfall 

A kind of "demotion gradient" starting with the most important tiers, and ended with the least. The top section holds the load-bearing, current content. Each section below loosens the standard for what belongs there. The shape signals where to focus and where to scan.

When it fits — the topic has a clear primary focus but accumulates orbital material over time. A project hub with a growing backlog. A personal manifesto with later addenda. A reading note that gathers annotations months after the original entry.

*Example, from a project hub:*

- High — the daily-driver dashboard, current priorities, the live work
- Low — secondary views, supporting work that's still active but not the headline
- Unsorted — recent additions that haven't been categorized yet
- Extra — adjacent material worth keeping but not central
- Old — archived drafts, abandoned threads, things from earlier seasons

The reader can stop wherever the signal stops mattering to them.

Wrong fit — when every section is equally important. The demotion gradient implies hierarchy; forcing one where none exists creates false signal.

### Thematic Groupings

This is when notes are grouped by theme (also called sectioned domains). Each section has its own theme that holds notes belonging together by topic, content type, or area of focus. Each one stands alone and could be read in any order. The MOC behaves more like a hub than a linear path.

When it fits — the topic divides into independent themes or facets that all stand on their own. *Historical & Scientific*. *Artistic & Creative*. Roles. Areas of life. Sub-systems of a project. Separate tools you use side by side.

> [!example] *Example, from a LYT MOC called Life Compass:*
> Note how the headers relate. (This example note is truncated, of course.)

```
- ### Roles, Relationships, & Present Environments
	- Roles
		- [[My Roles]]
	- Relationships
		- [[People MOC]]  
		- [[Life Birthdays]]
		- [[People Joy List]]
		- Communities & Groups
	- Present Environments
		- Tools
- ### Identity, Values, Habits, & Skills
	- Identity & Values
		- [[Touchstones]]
		- [[Personal Manifesto]]
		- [[My Values & Virtues]]
		- [[The Reminders List]]
		- Intentions
		- Kind of Person List
		- Past Experiences & Environments
	- Habits & Skills
		- [[Habits Map]]
		- [[Excellence MOC]]
		- Skill Stacks
- ### Goals, Interests, & Aspirational Experiences
	- Goals
		- [[Life Command ⌘]]
		- [[+ Plans and Reviews]]
	- Interests
		- [[I want to...]]
		- [[My Spark List]]
	- Aspirational Experiences
		- [[Travel List]]   
		- [[Bucket List]]  
	- [[My Obituary]]
```


Each themed section stands alone. The shape is wide and flat, not tall and stacked.

Wrong fit — a topic where one section relates strongly to the sections around it (use The Constellation), or where the boundaries between sections blur (use The Narrative), or where the structure is inherited from an external project (use The Framework).

### The Constellation

A constellation of related points. Each section is its own discrete topic; the connections between them form a pattern that emerges only when the points are seen together. There's no required order — the reader can move between points in any direction.

The shape is connected without being sequenced. Points don't rank against each other, and the reader can land on any one alone or trace freely between them. What holds the shape together is that each point belongs to the same pattern — they share a topic, a domain, a region of thought.

When it fits — the topic has connected facets that share a pattern. Related skills, virtues, concepts, or practices that all belong together but don't require strict sequence. They don't have to be gone through in a linear order and they don't have to have a hierarchy to them.

> [!example] *Example, from a LYT MOC called My Values & Virtues.*
> Note how the headers relate. (This example note is truncated, of course.)
> 
> 1. First Step
> 	- **Joy, Awe, and Wonder:** Smile, laugh, grin. Tap into the awe you feel about the Cosmos. Be fascinated by little things. Be an AMATEUR. 
> 2. One Step Ahead
> 	- **Vision**: *Boldly envision the future you want. Make goals to get there.* 
> 3. One Step Within
> 4. One Step Closer
> 5. One Step Back & Above

Each point belongs to the same pattern. The reader traces where they choose.

Wrong fit — a topic with parallel facets that don't relate to each other (use Thematic Groupings).

### The Framework

The MOC's structure mirrors an externalized framework that already exists out in the world — chapters of a book, sections of an essay, modules of a course, phases of a launch, parts of an anatomy. Each section of the MOC corresponds to a slot in the parent. Notes get filed where they belong inside the parent's frame.

When it fits — the topic is in service of an external project that already has its own structure. A book in progress (slot notes by chapter). An essay being drafted (slot notes by argument section). A course being built (slot notes by module). Any time the parent's frame is already defined and the MOC exists to populate it.

The defining feature is that the sections aren't invented for the MOC. They're inherited from something else, and the author's job is to drop notes into the right slot.

*Example, from a live workshop on the Mapping Method — see [[What is the Lure of the Ring (example)]]:*

The reference essay walks through four sections that show the framework emerging:

```
# Collect & Cluster to Collide
   [raw material — characters, locations, themes; "Hmm" notes
    that seed thought collisions for what the essay should be about]

# Outline 1
   - Intro
   - Point 1: Personal Relationships to the Ring
   - Point 2: ???
   - Point 3: Nature vs Industry
   - Close

# Outline 2
   - Intro
   - Point 1: Personal Relationships to the Ring
   - Point 2: Nature vs Industry  (was Point 3 in Outline 1)
   - Point 3: Our Lure to the Lord of the Rings stories  (new)
   - Close

# What is the Lure of the Ring  (working draft)
## Intro
## Personal Relationships to the Ring
## Nature vs Industry
## Our Lure
## Close
```

The framework — Intro · Point 1 · Point 2 · Point 3 · Close — is the standard frame of an essay. The MOC tracks how raw material gets collected, clustered, and then slotted into that frame across multiple outline passes. Outline 2 adjusts the slots after new thought collisions; the working draft is the same frame populated with prose.

This particular MOC blends Framework with the Mapping Method (Collect → Cluster → Collide) as a workspace section at the top, before the slotting begins.

That being said the framework architectural MOC shape is perfect for anyone writing a book, a research paper, a comic, and many other things where there is a somewhat clear shape or structure to the output, to the deliverable, to the externalized form.

A Framework MOC also pairs naturally with Thematic Groupings — keep one section that groups notes by theme (for exploration) and another section that slots the same notes by chapter or module (for action).

Wrong fit — when no external framework exists. The Framework needs something concrete to mirror. Without a parent project, this shape forces a structure that isn't there. Use Thematic Groupings or The Constellation instead.

### The Narrative

No formal sections. The MOC reads as flowing prose, with [[wiki-links]] woven into the sentences. Structure is implicit, carried by the order of paragraphs.

When it fits — the topic is essayistic. Sub-themes blur into one another. The value is in the connections between ideas, not the buckets that hold them.

This "Concepts Map" Example is a masterclass of weaving notes into **flowing paragraphs** with annotations, not a list. Here's a brief excerpt...*Example, from Concepts Map (excerpt):*

```
*A concept is a pattern, truth, or mechanism that has been given a name.*

Just like the primordial goop that collided together billions of years ago to spark life on earth, so do these **conceptual** collisions spark exciting and diverse ideas. 

## Daily reminders of powerful concepts
Why not string out these ideas into paragraphs? What a way to unearth hidden connections!

Starting some days, I'll consider how to apply three *strategic* mental models: [[OODA Loop]], [[E-shaped Understanding]], and [[Refraction Thinking]]. 

For my work as an editor/AE in TV, I know to improve my craft means the steady application of getting [[Reps]], creating the conditions for [[Flow]], which involves environmental  [[Forcing Function|Forcing Functions]], and considering when I can multitask [[Shadow Clone]]. 
```

Reading top-to-bottom is the experience. The links live inside the prose, not under headers.

Wrong fit — when readers need to scan for specific items quickly (prose is slower to skim than headers), or when the topic has clearly separable sub-areas that deserve their own sections.

## Bases where appropriate, never as the whole thing
Top MOCs use databases, queries, and filters for living tables. The hand-written prose around it is what makes it truly a living MOC for the user. A pure-query MOC is always less meaningful than one with a base alongside the user's words.

## Closing line / sendoff
Many of the strongest MOCs close with a question, a quote, or a way out:

- *"Wander leads to wonder. I wonder, what does wonder lead to?"*
- *"It's a travesty to not have a rich inner world. How are you cultivating yours?"*
- `Go to [[Maps]]` (Don't include more than a single link)

The MOC ends in a way that either turns the user outward or sends them to another note.

## User notes (maps are editable)
User can freely annotate maps of content with their own status: They might use a `mapState: 🟩` property, or a tag `#architect/build`, or give themselves notes `NOTE: Take text out of callouts for easier editing`. 

# Output checklist (when building an MOC)

When building an MOC, the output should:

1. Use the standard frontmatter
2. Open with a **stance line** — not "This is a MOC about X" but a sentence that frames **why this matters to the user**
3. Include a sibling-nav row if the topic has obvious siblings (e.g., a Guitar MOC sits next to `[[Music MOC]]`, `[[Vocals MOC]]`, `[[Jazz MOC]]`)
4. Annotate links with brief context, not bare wikilinks
5. Pick a blend of architectural MOC shapes based on the topic's natural geometry — but **never name the shape in the output**. It's a construction-side metaphor only.
6. Use single, descriptive, topic-native section headers. No metaphor prefixes. 
7. Use bold-first term bullets for scannable lists where the bolded part is the subject of the bullet.
8. End with a question, a quote, or a link to another relevant (often higher-order) note.
9. Mark itself: `#x/ai` or a one-liner banner so the user is always reminded at a glance what has been AI-seeded vs. personally developed.

# What to NOT do

- Do **not** generate a flat index of bare wikilinks (that's what the low-rank MOCs already look like — don't add more)
- Do **not** pre-populate dataview / Bases queries you can't validate
- Do **not** choose an architectural MOC shape before knowing the topic's natural geometry
- Do **not** skip the stance line because it sounds "fluffy"
- Do **not** polish too hard — the MOC should look like a workbench the user can mess up, not a finished doc. **Very important.**

---

Back to [[Sherpa System]] 
