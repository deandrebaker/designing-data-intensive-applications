# Designing Data-Intensive Applications

A structured read of *Designing Data-Intensive Applications*, 2nd edition
(Kleppmann & Riccomini, Feb 2026 — 14 chapters), with notes, builds, and
practice problems. Depth first; interview practice is how the depth gets
tested, not the goal.

**Started Sep 14, 2026; baseline end Mar 13, 2027.** No hard deadline — the
schedule slides rather than anything getting cut. Full design:
[`plan/2026-09-13-ddia-learning-plan.md`](plan/2026-09-13-ddia-learning-plan.md).
Live status: [`PROGRESS.md`](PROGRESS.md).

## The cycle

Each chapter budgets 10.75 hours. Retrieval comes before review at every
step:

1. **Read & recall** (3.5h) — one section at a time, then *book shut* and
   write its notes from memory
2. **Reread** (2.0h) — the whole chapter again, fixing the notes as you go
3. **Build** (3.0h checkpoint) — deliberately unpolished; MVP before moving on
4. **Quiz** (0.75h) — closed-book, closed-notes quiz with Claude, drawn from
   the notes
5. **Explain** (1.0h) — talk the chapter through with a non-technical person,
   then debrief the questions you fumbled
6. **Review** (0.5h) — spaced repetition

## The spine

Chapters 4–10 and 13 compound into one Go toy distributed key-value store in
[`builds/kvstore/`](builds/kvstore/) — storage engine, wire format,
replication, sharding, transactions, fault injection, Raft, CDC. Each chapter
stress-tests the last. Chapters 1, 2, 3, 11 and 12 get standalone builds;
chapter 14 has no build and trades it for an essay and a design problem.

## Commands

| | |
|---|---|
| `/cycle N` | Scaffold chapter N — files, build goal, timebox |
| `/quiz N` | Closed-book quiz from your notes, four escalating tiers |
| `/grade problem N` · `mock N` | Score against the rubric |
| `/review` · `/review exam` | Work the spaced-repetition queue · cumulative exam |
| `/interview N` · `/interview mock N` | Design problem or mock, Claude as interviewer |
| `/close N` | Verify phases, record hours, publish the one-pager, hand off |

## Layout

```
plan/         the design doc
notes/        chNN.md — one file per chapter, notes under the book's own headings
debriefs/     notes from the explain conversations
diagrams/     optional images, linked from the notes
builds/       code — kvstore/ is the spine; Claude never writes here
harness/      Claude-written scaffolding around builds, if any
problems/     design problems + mocks, with graded feedback
review/       spaced-repetition queue
```
