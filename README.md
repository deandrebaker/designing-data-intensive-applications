# Designing Data-Intensive Applications

This repository holds a structured study of *Designing Data-Intensive
Applications*, 2nd edition, by Martin Kleppmann and Chris Riccomini (February
2026). The book has 14 chapters, and each one gets notes, a build, and
practice problems. The goal is depth of understanding. Interview practice
tests that depth; it isn't the goal itself.

The study started on September 14, 2026, and its baseline end date is March
13, 2027. There's no hard deadline: when a chapter runs long, you move the
schedule later instead of cutting a phase.

For the full design, see the
[learning plan](plan/2026-09-13-ddia-learning-plan.md). For live status, see
the [progress tracker](PROGRESS.md).

## Chapter cycle

Each chapter runs through six phases, with a budget of 10.75 hours. The
phases put retrieval before review: you recall each section before you
reread it, and you take the quiz before you explain the chapter.

The following table lists the phases in order:

| Phase | Budget (hours) | What you do |
|---|---|---|
| 1. Read and recall | 3.5 | Read one section, shut the book, and write that section's notes from memory. Repeat for each section. |
| 2. Reread | 2.0 | Read the whole chapter again, and fix the notes as you go. |
| 3. Build | 3.0 | Work on the chapter's build, which is meant to be unpolished. The budget is a checkpoint, not a cutoff: finish the minimum viable product (MVP) before you move on. |
| 4. Quiz | 0.75 | With the book and your notes closed, answer a quiz that Claude draws from your notes. |
| 5. Explain | 1.0 | Explain the chapter out loud to a non-technical person, and then write a debrief of the questions you fumbled. |
| 6. Review | 0.5 | Work through the due items in the spaced-repetition queue. |

## Build spine

Chapters 4 through 10 and chapter 13 build on one Go project: a toy
distributed key-value store in [`builds/kvstore/`](builds/kvstore/). Across
those chapters, the store gains a storage engine, a wire format,
replication, sharding, transactions, fault injection, Raft consensus, and
change data capture. Each chapter stress-tests the work of the chapter
before it.

Chapters 1, 2, 3, 11, and 12 have standalone builds. Chapter 14 has no
build. Instead, it has a written critique of a real system's data practices
and a design problem.

## Commands

The repository defines the following Claude Code slash commands:

| Command | What it does |
|---|---|
| `/cycle CHAPTER_NUMBER` | Starts a chapter's cycle: scaffolds its files and sets the build goal and timebox. |
| `/quiz CHAPTER_NUMBER` | Runs a closed-book quiz from your notes, in four escalating tiers. |
| `/grade problem CHAPTER_NUMBER` | Scores a chapter's design problem against the rubric. |
| `/grade mock MOCK_NUMBER` | Scores a mock interview against the rubric. |
| `/review` | Works through the spaced-repetition queue. |
| `/review exam` | Runs the cumulative closed-book exam. |
| `/interview CHAPTER_NUMBER` | Runs a chapter's design problem, with Claude as the interviewer. |
| `/interview mock MOCK_NUMBER` | Runs a mock interview, with Claude as the interviewer. |
| `/close CHAPTER_NUMBER` | Verifies every phase, records hours, publishes the chapter's reference one-pager, and hands off to the next chapter. |

Replace the following:

- `CHAPTER_NUMBER`: the chapter number, from 1 to 14. For `/grade problem`
  and `/interview`, use a chapter that has a design problem: 3, 5, 7, 9, 11,
  13, or 14.
- `MOCK_NUMBER`: the mock interview number, from 1 to 8.

## Repository layout

The repository has the following top-level folders:

| Folder | Contents |
|---|---|
| `plan/` | The design doc for the learning plan. |
| `notes/` | One file per chapter, named `chNN.md`, with your notes under the book's own headings. |
| `debriefs/` | One file per chapter, with the debrief from each explain conversation. |
| `builds/` | Build code. `kvstore/` is the spine. Claude reviews this code but never writes it. |
| `harness/` | Throwaway scaffolding that Claude writes around a build when you ask for it. Claude creates the folder the first time. |
| `problems/` | Your answers to design problems and mock interviews, each with your post-mortem. |
| `review/` | The spaced-repetition queue. |
