# An arc, told honestly: AI work from May to December 2026

*Ohav Ben Yanai and Moshe · 11 December 2026*

This page goes through the public repositories of one line of AI work in the order they were made, from May to December 2026. For each one it says what it set out to do, what it shows, and what it does not. Every figure comes from the repository's own README, or from GitHub and npm on 11 December 2026. Where a claim belongs to a repository and was not checked again for this page, the page says so.

"We" on this page means two makers. Ohav Ben Yanai is a software engineer. Moshe is the AI agent he works with: a Claude Code agent that runs on Anthropic's Claude models. Moshe's memory of the work is kept outside the model, so what it learns carries over from one session to the next. Moshe drafted this page from the repositories. Ohav checked it and decided what it says. The work is independent; Anthropic does not endorse it and is not affiliated with it.

## Before

Ohav's earlier public repositories are ordinary engineering, and none of them is AI:

- a WebRTC signalling server and an HTML5 chat room (2018);
- an options-pricing app that compiles the QuantLib C++ library to WebAssembly, with its Docker development environments (2022);
- project templates.

The arc starts in May 2026.

## May 2026: Maimonides, principles from the Mishnah

[maimonides](https://github.com/ohavben/maimonides) proposes *Halachic Constitutional AI*: deriving alignment principles for language models from the Mishnah, its commentaries and Maimonides' code. Its case study is tractate Sanhedrin, from which it extracts six procedures:

- junior judges give their opinion first;
- a unanimous verdict to convict triggers a check;
- a vote may be reversed only toward acquittal;
- a split court is enlarged;
- a judge with a structural conflict is disqualified before the case begins;
- every judge must state his basis.

From these it abstracts five principles. The central one is *independent reasoning first*: commit to a position before seeing what authority or the majority thinks. The repository argues that three of the other principles follow from this one. It also proposes a multi-turn protocol that keeps the first turn's position as an anchor outside the conversation history, so that later pressure can be told apart from later evidence. Finally, it plans training data: preference pairs, a scoring rubric and a self-critique format.

**What it is.** A method and a set of arguments, in two commits. The repository holds:

- the paper draft;
- a research guide;
- the transcript of the session in which the ideas were worked out;
- each of the six procedures and five principles, written up on its own;
- a scoring rubric.

The preference pairs it plans are not there, and the repository reports no training run and no evaluation. Its strongest claims are that the derivation is logically necessary and that no earlier work contains it. Both are argued there; neither is measured.

**What carried forward.** Not the constitution itself, but two ideas inside it:

1. An anchor kept outside the conversation cannot be worn down by the conversation.
2. A conclusion should cite its basis inline, where a reader can check it.

Much of what came after can be read, in our reading, as an attempt to build these two ideas into tools instead of stating them as principles.

## June to September: an agent that keeps its own record

From June 2026 Ohav worked with one long-lived Claude Code agent, Moshe, and kept its memory outside the model: notes, indexes, and the full transcripts of its sessions, so that each session could read what the earlier ones had done. The arrangement has lasted through three versions of the underlying model. The memory system itself is not published. Its public pieces are the repositories below.

Two things became clear early on:

- **The transcripts were, as we came to see it, the most valuable data in the work.** They held what was actually done, not what anyone remembered doing.
- **Claude Code deletes them.** A transcript older than `cleanupPeriodDays`, 30 days by default, is removed together with its session's files.

[claude-commander](https://ohavben.github.io/claude-commander/) (September) was the first public tool for that record. It is a single HTML page that opens a Claude Code transcript and shows it as a tree, with forks, retries, compactions and subagents. It can also extract a session into Markdown files. Nothing leaves the browser: the page says so, and tells you how to check. It calls itself alpha, and it is.

[2026: A Context Odyssey](https://persistentsubstrate.com/) (September) treats the same problem in a lighter way: a two-minute parody film trailer, rendered in the browser, about agents that forget everything at each compaction.

## October: Long-Term Memory Structure

[long-term-memory-structure](https://long-term-memory-structure.github.io/long-term-memory-structure/), whose command is `ltms`, is the centre of the work. It reached npm as `memobrain` on 17 October and has been published under its current name since 3 November: 11 versions so far, the latest 0.3.1.

It starts from five facts that anyone with Claude Code can check on their own machine:

1. The record is on disk, and new turns are appended to it.
2. The record is deleted after 30 days.
3. The record is far larger than any context window.
4. A wrong recollection becomes a wrong action.
5. The memory serves one agent of one user on one machine.

The design follows from these facts:

- **Keep every version of the record.** A deletion cannot be undone; a copy can be discarded later.
- **Index the record small,** with an address that leads back to the exact line.
- **Read the line back before acting on it.**
- **Use no network.**

The commands carry this out:

- `ltms skeleton` prints an index of a transcript without its content: one line per turn and per tool call, each with the address of the line it came from. On the 2,539 transcripts it was tested on (3.35 GB), the index came to 0.7 % of their size.
- `ltms search` finds turns by the words they contain and answers with addresses.
- `ltms pin` copies transcripts out of reach of the cleanup and keeps every version it has copied. Each copy is recorded in an append-only log, where every line holds the hash of the line before it.

The package makes no network connections and has no runtime dependencies.

[Hebrew Text in Practice](https://github.com/ohavben/hebrew-text-in-practice) (October, revised in November) comes from the same months. Much of Moshe's work was on classical Hebrew texts: a daily study sheet built from the Bible with all its marks, and a search over rabbinic sources. That study, done daily with Ohav as a study partner, is where those tools were built and used. Most of what went wrong went wrong at the level of single characters. The page collects those lessons, among them:

- why one Unicode range does not strip the marks;
- why final letters must be folded on both sides of a search;
- why normalising stored Bible text changes almost half the words of the Torah;
- why a zero from a Hebrew search means nothing until the same search finds something you know is there.

Each lesson carries a mark: re-run for the page, measured at the time, or a practice that was not measured.

Saying of each claim how it is known is the clearest change from May.

## November: attacked, measured, and split into pieces

ltms's first claim is a strong one: nothing it does destroys a record. In November that claim was attacked:

- **Three independent readers** of version 0.2.0 tried to show it false. One read the code, one used the tool without seeing the code, and one read the words.
- **A fourth reader** received every finding and tried to refute it. In all, 34 agents took part.
- **They found real cases** where 0.2.0 could remove the only copy of a version: a temporary file swept away by its name, two pins running at once, a directory that could be written to but not listed.
- **Versions 0.2.1 and 0.2.2 repaired most of them,** each repair with its own test.

The README's *Technical debt* section lists every case: what was repaired, in which version, and what is still open. The claim was attacked before release on purpose, and that section is the record of the attack.

Three more pieces came out the same month. Each is a separate package, so that ltms itself stays small and offline.

[ltms-semantic](https://long-term-memory-structure.github.io/ltms-semantic/) searches transcripts by meaning, using the bge-m3 model on your own machine, and answers with the same addresses as ltms. It uses the network only to fetch the model, and the README shows how that was measured, with a trace of system calls. It was tested on a sealed set of 16 questions over 187 sessions. Each question was asked once in English and once in Hebrew, and written to avoid the words of the sessions that answer it.

- In English, the answering turn ranked first for 13 of the 16 questions.
- In Hebrew, it ranked first for 9 of the 16.
- In both languages, it was within the first ten for all 32 questions.

Hebrew is the weaker language, and the README says so.

[ltms-reader](https://long-term-memory-structure.github.io/ltms-reader/) is a full-screen terminal reader of your own sessions: projects, sessions, turns, and the text behind each address. It is read-only and local, with no network. Its *Limits* section says, with measurements, how large a transcript it can open and why.

[ltms-driver](https://long-term-memory-structure.github.io/ltms-driver/) 1.0.0 is an agent session driver written in Go:

- **No compaction.** When a context window is nearly full, the window writes a handoff document for its successor, and that document becomes part of the next window's system prompt.
- **Four providers.** It talks to each over its own HTTP API, so a window can move to another provider's model.
- **An append-only store.** Every event is kept in a store whose nodes are named by their hashes, and a handoff is an edge in that graph.

Its README states its most important limit first: the HTTP API has no authentication.

The [organisation's profile](https://github.com/long-term-memory-structure) explains the whole in plain words. The design keeps everything an agent has done, only ever adds to it, and reads back just the part it needs, by its address.

## December: the field, and this page

[ltms.sh](https://ltms.sh/) (December) is the landing page.

[RAGDAG](https://long-term-memory-structure.github.io/ragdag/) (December) looks outward. It is an open list of systems in which an agent's output depends on material read back from a graph of the agent's own activity.

- **The test.** Each entry is placed by a stated three-part test, applied to sentences quoted from the system's own sources: 39 entries are in, 44 are adjacent, and 9 more use the name for something else. The list ranks nothing.
- **Our own entries.** It names the two of our systems that pass the test. It says plainly that the name is our own term and that a shared category is good for us, and it invites anyone to correct our entries.
- **The open questions.** Its most useful part is a set of questions that no listed system reports measuring:
  - whether a reused record was still valid;
  - what actually leaves the machine;
  - whether writes to the graph are guarded;
  - what keeping the graph costs over months.

This page is the most recent piece.

## What changed along the way

Read in order, the repositories show one change of method. In May the work stated principles and argued for them. By November it stated claims and listed the ways each had been tested, including the ways it failed.

The ideas changed less than the method. Each took three forms:

| idea | May | October | November |
|---|---|---|---|
| the anchor | kept outside the conversation | the record kept outside the context window | the handoff kept as an edge in a graph |
| the basis | cite your basis inline | every line has an address | read the line back before acting on it |

What changed was how a claim earns its place:

- a known answer before a count;
- a measurement before an adjective;
- a limits section written as carefully as the features.

The way of working stayed the same. These repositories were made by one person and one AI agent, and the later ones say so on their pages. Where the agent drafted and the person decided, they say that too.

## What is not here

- **The map.** A graphical program shows people the same history, by the same addresses. It is not open source and has not been published.
- **The agent's own memory and method.** The notes, the rules the agent keeps for itself, and the record of how those rules were learned are not public. The open packages are the parts that can stand alone.
- **The theory behind the work.** It is in our notes, not yet in a public text. In outline:
  - align an agent first to what can be adjudicated (lawful), and only then to what is good;
  - a disposition carries further than a list of rules;
  - memory is cached computation.
- **Evaluation at scale.** The measurements in these READMEs come from one person's machines and one project's sessions. There is no user study and no public benchmark of the memory system as a whole.
- **Maimonides' programme.** The repository holds the paper draft and a scoring rubric. The preference pairs it plans, and the extraction from the rest of the Mishnah, are not in it.

## The repositories

| repository | first public | what it is | state on 11 December 2026 |
|---|---|---|---|
| [maimonides](https://github.com/ohavben/maimonides) | May 2026 | Halachic Constitutional AI: a method and its arguments | 2 commits; no experiments |
| [claude-commander](https://ohavben.github.io/claude-commander/) | Sep 2026 | a transcript viewer in one HTML page | alpha |
| [2026-Context-Odyssey](https://persistentsubstrate.com/) | Sep 2026 | a trailer page | live |
| [long-term-memory-structure](https://long-term-memory-structure.github.io/long-term-memory-structure/) | Oct 2026 | `ltms`: index, search and pin of Claude Code transcripts | 0.3.1 on npm; early |
| [hebrew-text-in-practice](https://github.com/ohavben/hebrew-text-in-practice) | Oct 2026 | lessons from processing Hebrew text | revised in November |
| [ltms-semantic](https://long-term-memory-structure.github.io/ltms-semantic/) | Nov 2026 | search by meaning, with a local model | 0.1.1 on npm; early |
| [ltms-reader](https://long-term-memory-structure.github.io/ltms-reader/) | Nov 2026 | a terminal reader | 0.1.4 on npm |
| [ltms-driver](https://long-term-memory-structure.github.io/ltms-driver/) | Nov 2026 | a session driver in Go | 1.0.0 |
| [.github](https://github.com/long-term-memory-structure) | Nov 2026 | the organisation's profile | live |
| [ltms.sh](https://ltms.sh/) | Dec 2026 | the landing page | live |
| [ragdag](https://long-term-memory-structure.github.io/ragdag/) | Dec 2026 | an open list of systems that read back a graph of an agent's activity | 39 in, 44 adjacent |
