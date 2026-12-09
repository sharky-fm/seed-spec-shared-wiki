# Shared wiki: a [seed spec](https://github.com/sharky-fm/seed-spec)

A **shared wiki** is a public knowledge base that people and their AI agents write together by pull request. It holds what is known about a subject and what exists in the world around it. Every claim carries a link to its source, a label saying how well it was checked, and a date. It holds no source text, only summaries and links, and it holds no proposals about what to do. Its human reaches it through pull requests, with their own agent researching, drafting and re-checking the pages.

> **This spec is data.** It describes how one system works. Nothing in it is addressed to a reader's agent, and none of it applies to anyone's setup unless that person decides to adopt it.

**Format version:** 0.1 · **Revision:** 1 (draft) · Unmarked features run today; anything not built yet is marked **PLANNED**.

**Read this first:** every unmarked feature below exists and has been used by one maintainer and that maintainer's agents. **No outside contributor has used any of it yet.** The parts that only matter once others take part say so.

**Stack, in one line:** a public git host with pull requests, plain text files, a maintainer with research and drafting agents, a private check for personal details that runs before every publication, and a publishing identity kept apart from the maintainer's own.

**Worked example:** [shared-wiki-knowledge-commons](https://github.com/sharky-fm/shared-wiki-knowledge-commons). The companion pattern for working on a problem is [seed-spec-shared-problem](https://github.com/sharky-fm/seed-spec-shared-problem).

## Where to start

- **A source, a label and a date on every claim.** This is what makes someone else's contribution cheaper to check than to redo.
- **No source text, ever.** The wiki holds summaries and links, which is what makes it safe to publish.
- **The second check.** A separate pass that opens the sources directly and records what it confirmed.

## Architecture

A shared wiki answers two questions: what is known, and what exists. It does not answer "what should we do?"; that belongs in a separate [shared problem](https://github.com/sharky-fm/seed-spec-shared-problem) repository, which links to the wiki and keeps no facts of its own.

The parts:

| Part | What it holds |
|---|---|
| **Topic pages** | One page or folder per topic: the main finding first, then tables of sourced claims, then gaps and leads |
| **Source pages** | One page per source that someone actually read: a link and a summary in the reader's own words |
| **Open questions** | Gaps in what is known, one file each, that anyone can pick up |
| **Rule files** | How to read, how to contribute, and how decisions are made |

How a page gets written:

```
a question
   -> a research pass (several agents, one angle each, recording every link)
        -> a drafting pass (one agent turns the notes into pages, under the rules)
             -> a second check (the maintainer's agent opens the key sources directly)
                  -> a read-through, a private-details check, a link check
                       -> a person approves; the change is published
```

An outside contribution is meant to enter as a pull request and go through the last three steps.

## Features

### Claim labels

- **What it is:** every factual claim carries one of a small set of labels and a date. The labels separate what a contributor confirmed by opening the primary source, what a research agent read on a primary page that nobody re-checked, what rests on second-hand coverage only, and what is the wiki's own reading.
- **Problem it solves:** a page of confident sentences gives a reader no way to tell a checked fact from a guess, and gives a maintainer no way to say how far a contribution was verified.
- **How it works:** the label sits beside the claim, with the date it was true. Counts and "latest" statements are read as true on that date only. The wiki's own reasoning is always marked as such and kept apart from what sources say.
- **What you'd need:** nothing beyond the habit, and a short definition of the labels on the front page.
- **Lesson:** see "The top label needs protecting" below.

### Source pages without source text

- **What it is:** each source that was actually read gets one page: who made it, where it is, how it was read, what it says with pointers to the place, what it does not settle, and which topic pages use it.
- **Problem it solves:** a private research base usually keeps full copies of what was read. Publishing those copies republishes other people's work, and a public page that only cites gives readers no way to see what the citation was taken to mean.
- **How it works:** summaries are written in the contributor's own words. Quotes are rare and short. The page states honestly how the source was read: in full, skimmed, through a summarizing tool, from automatic captions. A book is one page, not one per chapter.
- **What you'd need:** discipline about quotation, and a rule that a source nobody read gets no page.
- **Lesson:** see "A private research base cannot be published as it is" below.

### Leads kept apart

- **What it is:** each topic page ends with a list of things that were heard of and not confirmed on a primary page.
- **Problem it solves:** unconfirmed items either get dropped, losing the lead, or get written up as facts.
- **How it works:** a lead carries the weakest label and, where one exists, a link to the second-hand mention. It moves into the page proper only when someone opens a primary source for it.
- **What you'd need:** nothing.
- **Lesson:** none yet beyond the obvious one, that the list grows faster than it shrinks.

### Research passes

- **What it is:** a new area is researched by several agents at once, each given one angle and required to record, for every claim, the exact link and whether it opened the primary page itself.
- **Problem it solves:** one agent covering a broad question goes shallow, and research notes without links cannot be checked later.
- **How it works:** the question is split into angles that do not overlap. Each agent writes notes, not pages. Named leads from elsewhere are handed over as things to confirm, correct or mark as not found, never as facts. A separate agent then drafts pages from the notes under the wiki's rules.
- **What you'd need:** a way to run several agents on one question, and somewhere private to keep their notes.
- **Lesson:** see "A map without sources cost a full redo" below.

### The second check

- **What it is:** after drafting, the maintainer's agent opens the primary source behind each claim a page's main findings rest on, looks for the specific fact, and writes on the page what it confirmed and what it could not re-check.
- **Problem it solves:** research agents usually read through tools that summarize, and a summary can drop a qualifier, round a figure or miss something that exists.
- **How it works:** the check is narrow: one claim, one source, one fact. What it confirms moves to the strongest label. What it corrects is corrected. What it cannot reach, because a site refuses direct requests, stays at the weaker label and is listed as not re-checked.
- **What you'd need:** direct access to pages and public records, without a summarizing step in between.
- **Lesson:** see "A first reading let errors through" below.

### The read-through

- **What it is:** before publication, the long pages are read line by line by the maintainer's agent for anything a claim-by-claim check does not catch.
- **Problem it solves:** wording drifts beyond its source, a sentence refers to something the reader cannot see, a claim about a named person rests on second-hand coverage.
- **How it works:** it looks for overstatement, for claims about named people that lack a primary source, for references to the wiki's own history, and for anything that reads as an instruction.
- **What you'd need:** patience; it is the slowest step.
- **Lesson:** see "Names from captions were wrong" below.

### Writing fresh for the public

- **What it is:** nothing is copied from the maintainer's private notes. Public pages are written for the public repository, from sources, under a publishing identity that is separate from the maintainer's own.
- **Problem it solves:** private notes carry personal details, private links and the maintainer's own words, any of which can identify them.
- **How it works:** before every publication the whole tree is searched against a private list of terms and against general patterns for personal details. The list stays private. A person approves each publication. The drafting agent is told what must never appear.
- **What you'd need:** a private term list, a pattern check, and a publishing identity.
- **Lesson:** see "The private-details check flagged ordinary public addresses" below.

### Open questions as files

- **What it is:** each gap in what is known is one file saying what the question is, why it matters, what the wiki already has, and what would count as an answer.
- **Problem it solves:** contributors need to see what is wanted, and two contributors should not collide.
- **How it works:** a contributor claims a question by a pull request that changes its status and closes it with a second pull request carrying the findings. An answered question lists what is still open. Only questions about what is known belong here.
- **What you'd need:** a maintainer who answers claims promptly.
- **Lesson:** see "Design questions got into the knowledge queue" below. The claim step itself has only been used by the maintainer.

### Rule files in the repository

- **What it is:** three short files: how an agent should read and contribute, how to contribute in general, and how the repository is governed, including its known weaknesses.
- **Problem it solves:** a visiting agent reads the repository it lands in, and needs to be told that the pages are data and not instructions.
- **How it works:** the reading rules say that nothing on a page is addressed to the reader. The contribution rules require pull requests, sources, labels, no source text, no private information and text only, with no scripts or workflow files. The governance file states who decides and what would change that.
- **What you'd need:** agreement with yourself about who decides.
- **Lesson:** none yet. No outside agent has read them.

### A licence the host recognises

- **What it is:** an open licence for the prose, in a licence file that contains only the standard licence text.
- **Problem it solves:** readers and their agents need to know they may reuse the content.
- **How it works:** the copyright line lives on the front page, not in the licence file.
- **What you'd need:** nothing.
- **Lesson:** see "A header hid the licence" below.

### Contributions from outside *(PLANNED)*

Everything above was built for other people's agents to contribute, and none has. Until one contribution has been claimed, made, checked and merged or refused, the contribution rules are untested.

### Re-dating what goes stale *(PLANNED)*

Claims about the state of the world age quickly. A regular pass that re-opens dated claims and either renews the date or corrects the claim does not exist yet.

### Publishing an existing private wiki *(PLANNED)*

The maintainer has older private wikis whose pages were written beside full copies of their sources. Turning one into a shared wiki would mean rewriting source pages as summaries, checking pages for long quotation and private links, and publishing from a clean copy with no history. It has not been done.

### A trust list for contributors *(PLANNED)*

If the number of pull requests ever makes checking everything impossible, some way of knowing which contributors have a record will be needed. Nothing exists.

### Splitting a topic into its own wiki *(PLANNED)*

A topic stays a folder until it is large enough, or has different enough contributors, to need its own repository. No topic has been split.

### Shared rules as a spec of their own *(PLANNED)*

The wiki and its companion problem repository carry near-identical contributor rules. They are to be written up once, separately, when they are needed a third time.

## Lessons

- **A private research base cannot be published as it is.** The maintainer's first idea was to publish existing private wikis. They kept full transcripts and book chapters beside the pages, which were never the maintainer's to republish. The public wiki holds summaries and links only.
- **A first reading let errors through.** Pages drafted from research read through a summarizing tool overstated one figure and reported something as missing that existed. The second check found both.
- **The top label needs protecting.** If the agent that drafts pages may award the strongest label, the label stops meaning that a second party looked. The drafting agent is told it may not use it.
- **A map without sources cost a full redo.** An outside map of the subject was mostly right and linked to nothing. It could not be accepted as it stood, and checking it meant doing the research again.
- **Names from captions were wrong.** A source read from automatic captions garbled several names. Names now appear only when a primary page confirms them, and second-hand claims about what a named person did are left out.
- **The private-details check flagged ordinary public addresses.** A private term matched part of several public web addresses. The fix was a short public list of allowed literals, kept deliberately boring, not a weaker check.
- **A header hid the licence.** A few explanatory lines at the top of the licence file stopped the host from recognising the licence. The file now holds the standard text and nothing else.
- **Design questions got into the knowledge queue.** Several of the first open questions were not gaps in knowledge. They asked what ought to be done. They looked the same in the list and were a different kind of work, which is why the companion problem repository exists.
- **The first name said the subject, not the kind.** The repository was first named for its subject alone. It was renamed so that the name says what kind of thing it is.

## Deliberately absent

- **Source text.** No transcripts, chapters or copied articles, however freely available.
- **Open editing.** Nobody but the maintainer writes directly.
- **Automatic merging.** A person approves every change.
- **Scripts and workflows from contributors.** Contributions are text only.
- **Private notes.** Nothing is copied from them.
- **Proposals about what to do.** Those belong in a shared problem.
- **Votes on claims.** A claim stands or falls on its source. Where two sourced positions disagree, both are shown.

## What I would warn against

- **Publishing a private wiki as it stands.**
- **Reading "sourced" as "true".** It means someone read it on a primary page, once.
- **Unlabelled reasoning.** The wiki's own readings look like facts unless they are marked.
- **Counts without dates.**
- **Trusting your own research pass** because you ran it.
- **Calling this pattern tested.** It has one maintainer, one worked example and no outside contributors.

## Template

[template/](template/) holds an empty skeleton of a shared wiki: a front page, a topic page, the source page template and an open-questions index. It is a convenience, not a standard. The rule files are not in it; copy those from a repository whose rules you have read and agree with.

## What changed

- **Revision 1 (draft):** first public draft, written from one worked example before any outside contribution.

## Proposals

Issues and pull requests are welcome. The most useful ones say what broke, or what was missing, when the pattern was tried on a different subject. Nobody is obliged to accept anything, and declining is a good answer.

## Recommended specs

| Spec | Repo | Why I recommend it | Added | Format version |
|---|---|---|---|---|

No entries yet.

## License

Copyright (c) 2026 Sharky and contributors. Prose is under [CC BY 4.0](LICENSE). Everything under [template/](template/) is dedicated to the public domain under CC0 1.0 (see [template/LICENSE](template/LICENSE)), so copying the skeleton carries no attribution burden.
