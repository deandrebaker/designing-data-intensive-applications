# DDIA learning plan: design

This document is the approved design for the learning plan, and the
repository is scaffolded from it. The author, deandrebaker, wrote it with
Claude. It covers the 2nd edition of the book, which has 14 chapters.

The design has the following history:

| Date | Change |
|---|---|
| September 13, 2026 | Designed and approved. |
| September 13, 2026 | Remapped to the 2nd edition. |
| September 26, 2026 | Revised after a review. |
| November 1, 2026 | Reworked the chapter cycle around per-section recall notes. |
| December 16, 2026 | Reworked the explain phase as a spoken conversation, and dropped optional diagrams. |

## 1. Purpose

This plan builds genuine system design skill by pairing *Designing
Data-Intensive Applications* (DDIA), 2nd edition, by Martin Kleppmann and
Chris Riccomini (February 2026), with a structured practice loop. The primary
goal is depth of understanding. Interview performance is a test of that
understanding, not the target itself.

## 2. Learner context

The plan is built around the following learner profile:

- Has about four years of full-stack engineering experience: two years of
  internships and two years full time.
- Learns best by reading, seeing visuals, explaining what they've learned,
  and practicing problems. The six-phase cycle covers reading, explaining,
  and practicing, and the reference one-pagers that `/close` publishes
  supply the visuals (§10).
- Has six to eight hours a week available, sustained.
- Has no hard deadline. Given the choice, would rather slow down and finish
  every phase than skip one to hold a date (§8).
- Wants Claude actively in the loop each cycle, quizzing and grading, not
  only producing material.

## 3. Success criteria

By the end of the plan, you have the following:

1. A working toy distributed key-value store in Go, built incrementally,
   with a Git tag for each spine chapter so that you can read its evolution
   as a diff
2. All 14 chapters in `notes/chNN.md`, with every section first written from
   memory and then revised on a full reread
3. All 14 chapters explained out loud to a non-technical listener, each
   followed by a debrief that answers every fumbled question from the book
   and queues it for review
4. Seven design problems plus eight timed mock interviews, at least two of
   the mocks with a human interviewer, and each with a written post-mortem
5. A spaced-repetition queue that you've worked continuously, and a
   cumulative closed-book exam at the start of the interview block (§7)
   that shows chapter 4 material is still retrievable cold months later

The real test: given an unfamiliar system design problem, you can name the
failure modes before you name the components.

## 4. The chapter cycle

Each chapter has a budget of 10.75 hours: about 12 to 13 days at 6 hours a
week, or 9 to 10 days at 8 hours a week. Retrieval comes before review at
every step: you recall each section before you reread the chapter, and you
take the quiz before the explain conversation.

The budgets are first guesses. The `/close` command records the actual hours
for each phase in `PROGRESS.md`. After chapter 3, Claude proposes new budgets
from three chapters of real numbers, and you decide whether to adopt them.

The following table lists the phases in order:

| Phase | Budget (hours) | What you do |
|---|---|---|
| 1. Read and recall (closed-book) | 3.5 | Work one section at a time. Read the text under one heading, and shut the book. Then copy the heading exactly into `notes/chNN.md`, and write that section's notes under it from memory. Repeat for the next section. Don't take notes with the book open: transcription feels productive but teaches little. When something confuses you, mark it and move on; the reread settles it. |
| 2. Reread | 2.0 | Read the whole chapter again with the book open, and fix the notes as you go: what's wrong, what's missing, and what's muddled. |
| 3. Build (timeboxed) | 3.0 | Write the chapter's Go exercise. It's unpolished by design: the goal is to hit the wall the chapter describes. When the three-hour timebox expires, stop and write in `NOTES.md` where you got stuck and what's left. Then keep going until the build's minimum viable product (MVP) is done (§5). The timebox is a checkpoint, not a cutoff. |
| 4. Quiz (with Claude, closed-book) | 0.75 | Run `/quiz` with the book and the notes shut. The questions come from your notes, and the last tier attacks your build. Misses, plus three to five core items for the chapter, go into the retrieval queue. |
| 5. Explain (out loud) | 1.0 | Explain the chapter in conversation to a non-technical person, such as a friend, partner, or family member, and ask them to stop you whenever they're lost. Their questions find the gaps: wherever you stall, or can answer only with jargon, you don't understand it yet. Afterward, write a short debrief in `debriefs/chNN.md`: each question you fumbled, what you said, and the book's answer with its heading. Add each question to `review/queue.md` too. |
| 6. Spaced review | 0.5 | Work through the due items in `review/queue.md` cold. |

The seven cycles listed in §6 also include a design problem: 45 minutes
timed, plus about 30 minutes for grading and the post-mortem. Those cycles
run about 1.25 hours longer, and the build keeps its full scope.

Each cycle ends with `/close`, which checks that every phase is done,
records hours, and hands off to the next chapter.

**Note:** Expect friction. For the first several chapters, shutting the book
after each section feels bad, and opening it to check is tempting.
Closed-book recall always feels this way. That discomfort is the mechanism
working.

## 5. The build spine

Chapters 4 through 10 and chapter 13 compound into one system: a toy
distributed key-value store in Go, built as a single module in
`builds/kvstore/`. Chapters 1, 2, 3, 11, and 12 get standalone exercises,
and chapter 14 has no build. Go is the spine's language because its
concurrency primitives make replication and consensus work materially
clearer, and because it's close to what real infrastructure is written in.

The 2nd edition keeps the 1st edition's relative order of the spine
chapters, so the compounding design carries over intact. The only
differences are that the numbering shifts by one from chapter 4 onward, and
that the 2nd edition adds two chapters.

The following table lists each chapter's build:

| Chapter | Type | Build |
|---|---|---|
| 1. Trade-Offs in Data Systems Architecture | Standalone | Same dataset, two architectures: run one analytical query workload against a row store (SQLite) and a column store (DuckDB), and measure the gap. This instruments the chapter's operational-versus-analytical divide directly. |
| 2. Defining Nonfunctional Requirements | Standalone | A load generator and a latency histogram. Demonstrate that mean latency lies, and that 99th-percentile (p99) latency amplifies across a fan-out. |
| 3. Data Models and Query Languages | Standalone | Model one domain three ways (relational, document, and graph), and run the same three queries against each. Feel join pain and schema-on-read pain directly. |
| 4. Storage and Retrieval | Spine | An append-only log with a hash index (Bitcask-style), then a memtable that flushes to sorted string tables (SSTables), followed by compaction: a mini log-structured merge-tree (LSM-tree). Benchmark it against SQLite's B-tree. |
| 5. Encoding and Evolution | Spine | The store's wire format: length-prefixed binary with field tags. Evolve the schema, and prove backward and forward compatibility by replaying old bytes against new code. |
| 6. Replication | Spine | Single-leader replication over that wire format. Inject lag, reproduce read-your-writes and monotonic-read violations, and then fix them. |
| 7. Sharding | Spine | Consistent hashing with virtual nodes, a routing layer, and a rebalance operation. Manufacture a hot shard with skewed keys. |
| 8. Transactions | Spine | Multi-version concurrency control (MVCC) snapshot isolation over the storage engine. Write a test that produces write skew, and then prevent it. |
| 9. The Trouble with Distributed Systems | Spine | A fault injector for network partitions, message reordering, delays, and clock skew. Point it at your own cluster. This is the cycle that reveals chapters 6 through 8 to be wrong. |
| 10. Consistency and Consensus | Spine (anchor) | Raft leader election and log replication, replacing the hand-rolled chapter 6 replication. Run it under the chapter 9 fault injector. |
| 11. Batch Processing | Standalone | MapReduce from scratch: map, shuffle and sort, and reduce. Implement both a reduce-side join and a broadcast hash join, and measure the gap. |
| 12. Stream Processing | Standalone | A toy Kafka: a partitioned append-only log with consumer offsets. Then windowed aggregation, event time versus processing time, and late arrivals. |
| 13. A Philosophy of Streaming Systems | Spine (tie-off) | A change data capture (CDC) pipeline: tail a log from the spine, publish to the chapter 12 event log, and materialize a derived, read-optimized view. That's the whole spine in one dataflow. Which log to tail is an open question later in this section. |
| 14. Doing the Right Thing | Standalone | No build. The freed time goes to a written critique of a real system's data practices, plus this cycle's design problem. |

### Git tags

The `/close` command tags each spine chapter, from `ch04-complete` to
`ch13-complete`. Tags cover the whole repository, so scope a diff to the
spine. The following diff is itself a deliverable: it shows, in your own
code, what consensus bought over naive leader-follower replication.

```sh
git diff ch06-complete..ch10-complete -- builds/kvstore
```

### Scope notes

Before you write code for a spine chapter, start that chapter's section of
`builds/kvstore/NOTES.md` with a three-line scope note. The following table
describes each line:

| Line | What it holds |
|---|---|
| MVP | The chapter's build as the table earlier in this section specifies it, listing first what the next spine chapter depends on. Build that part first. The cycle doesn't close until the MVP is done. |
| Stretch | Anything beyond the spec that tempts you. It's optional: log what you left instead of carrying it as debt. |
| Ignored | Interactions you deliberately leave out. "Single node only" is one example. |

Three chapters need their scope settled before they start:

- Chapter 4: one build packs a hash-indexed log, an LSM-tree, and a SQLite
  benchmark. Expect it to run well past three hours.
- Chapter 8: decide in the scope note whether MVCC runs on a single node or
  across the chapter 7 shards.
- Chapter 10: Raft is the biggest build in the plan, similar in scope to the
  Raft labs in MIT 6.5840, which take students many times three hours. Write
  its MVP and Ignored lines before the chapter starts, and expect the cycle
  to run long.

### Open questions for you to answer

This plan deliberately leaves two design questions open. They're yours to
work out: Claude doesn't answer them before you've committed to your own
answer (`CLAUDE.md` rule 1). The `/cycle` command restates each one, without
hints, when it's raised and again before it's due. Write each answer in the
scope note of the chapter in its Answer before column: chapter 6 for the
first question, and chapter 13 for the second.

| Raised at | Answer before | Question |
|---|---|---|
| `/cycle 6` | The chapter 6 build | In chapter 9 you'll need to partition, delay, and reorder messages between the nodes you connect in chapter 6. How will you do that? |
| `/cycle 10` | The chapter 13 build | After chapter 10, which log should the chapter 13 CDC pipeline tail, and why? |

Think about the first question during chapter 6, not chapter 9. Claude
doesn't raise it in a chapter 6 review, because the conventions in
`CLAUDE.md` steer reviews away from suggesting abstraction layers. This
table is the only reminder.

## 6. Design problems

The plan has seven design problems, each placed right after the chapter that
unlocks it.

Each problem runs through `/interview`. Claude plays the interviewer and
holds back the requirements until you ask for them, because the rubric's
first dimension scores whether you asked. Talk the problem through out loud
as you type. Your answer goes in `problems/chNN-SLUG.md`. Then run
`/grade problem`, and write a post-mortem at the bottom of the answer file.

The following table lists the problems:

| After chapter | Problem | Focus it forces |
|---|---|---|
| 3 | URL shortener | Data model, access patterns, read/write ratio |
| 5 | News feed or activity stream | Fan-out on write versus fan-out on read; schema evolution across a rollout |
| 7 | Sharded rate limiter and counter at scale | Partitioning, hot keys, approximate versus exact counts |
| 9 | Distributed job scheduler | Failure detection, at-least-once versus exactly-once |
| 11 | Metrics or observability system | Time-series storage, rollups, batch pipelines |
| 13 | Payment ledger | Event sourcing, derived views, auditability, idempotence |
| 14 | User data deletion and consent pipeline | Deletion across derived data and backups, consent propagation, retention |

The chapter 14 problem is the only one with no 1st-edition equivalent. It's
also the hardest to fake: deletion is trivial to promise and genuinely
difficult to implement once data has been replicated, cached, and derived
into three other places. That's exactly what the preceding 13 chapters
built.

## 7. Interview block

The interview block lasts four weeks and starts once chapter 14 closes. Its
baseline dates are February 14 to March 13, 2027. For the review queue, its
weeks count as cycles 15 through 18.

The block has three parts:

- A cumulative exam first. The first week opens with `/review exam`, a
  closed-book exam drawn from every chapter's items, graduated ones
  included. It's the real test of success criterion 5.
- Eight mock interviews. Do two timed 45-minute mock designs each week,
  drawn from the standard question bank, run through `/interview mock`, and
  done out loud. Do at least two with a human interviewer: real interviews
  are a spoken conversation with someone who pushes back, which a solo
  written answer can't rehearse.
- A grade and a post-mortem for each mock. Score each mock against the
  design-problem rubric with `/grade mock`, and then write a post-mortem
  that names the single biggest gap in the answer. Each mock's file is
  `problems/mockNN-SLUG.md`.

## 8. Schedule

The following dates are baselines from the original plan, not deadlines.
Each cycle starts when the previous one closes, and `PROGRESS.md` records
the actual dates beside the baseline so that drift stays visible.

| Cycle | Baseline dates |
|---|---|
| Chapter 1: Trade-Offs in Data Systems Architecture | September 14 to 23, 2026 |
| Chapter 2: Defining Nonfunctional Requirements | September 24 to October 3, 2026 |
| Chapter 3: Data Models and Query Languages | October 4 to 13, 2026 |
| Chapter 4: Storage and Retrieval | October 14 to 23, 2026 |
| Chapter 5: Encoding and Evolution | October 24 to November 2, 2026 |
| Chapter 6: Replication | November 3 to 12, 2026 |
| Chapter 7: Sharding | November 13 to 22, 2026 |
| Chapter 8: Transactions | November 23 to December 2, 2026 |
| Chapter 9: The Trouble with Distributed Systems | December 3 to 12, 2026 |
| Chapter 10: Consistency and Consensus | December 13 to 22, 2026 |
| Holiday pause | December 23, 2026 to January 3, 2027 |
| Chapter 11: Batch Processing | January 4 to 13, 2027 |
| Chapter 12: Stream Processing | January 14 to 23, 2027 |
| Chapter 13: A Philosophy of Streaming Systems | January 24 to February 2, 2027 |
| Chapter 14: Doing the Right Thing | February 3 to 12, 2027 |
| Interview block | February 14 to March 13, 2027 |

### Overrun policy

There's no hard deadline, so when a cycle runs long, slow down and never
skip. The schedule slides: every later date moves, the interview block
included. Don't cut any phase to catch up: not the build's MVP, and above
all not the per-section recall in phase 1, which has the highest learning
per hour and the strongest temptation to skip. The `/close` command logs
each slip in `PROGRESS.md`, so the re-budget after chapter 3 has real data.

The holiday pause stays on the calendar as a break. Whichever chapter is in
progress pauses with it, and nothing in the review queue comes due, because
cycles count chapters, not weeks (§10).

## 9. Repository structure

The repository has the following layout:

```text
├── CLAUDE.md              # tutor rules: withhold explanation until attempt
├── PROGRESS.md            # cycle tracker, phase checkboxes, dates, hours
├── README.md              # overview, commands, and layout
├── plan/                  # this design doc
├── notes/chNN.md          # one per chapter: the book's headings, your notes under each
├── debriefs/chNN.md       # notes from the explain conversations
├── builds/                # all yours: Claude reviews, never writes
│   ├── ch01-row-vs-column/
│   ├── ch02-latency-harness/
│   ├── ch03-three-models/
│   ├── kvstore/           # the spine: one Go module, chapters 4-10 and 13
│   ├── ch11-mapreduce/
│   └── ch12-eventlog/
├── harness/               # Claude-written scaffolding around builds, if any
├── problems/              # chNN-SLUG.md design problems, mockNN-SLUG.md mocks
├── review/queue.md        # spaced-repetition retrieval queue
└── .claude/
    ├── settings.json      # denies Claude's file edits under builds/
    ├── commands/          # /cycle /quiz /grade /review /interview /close
    └── rubrics/           # design-problem rubric
```

In file names, `NN` is a two-digit number, such as `04`: the chapter number
in `chNN` and the mock number in `mockNN`. `SLUG` is a short name for the
problem.

## 10. Tooling

### Slash commands

The repository defines the following Claude Code slash commands:

| Command | Behavior |
|---|---|
| `/cycle CHAPTER_NUMBER` | Scaffolds the chapter: creates the explain-debrief stub, updates `PROGRESS.md`, states the build goal and timebox, and restates any open question from §5. Stops if the previous chapter isn't closed. |
| `/quiz CHAPTER_NUMBER` | Runs a closed-book, closed-notes quiz drawn from your notes, in four escalating tiers: recall the mechanism, apply it to a scenario, argue the tradeoff, and answer an adversarial question about your build. For example: "Your chapter 6 replication drops writes under this partition. Why, and what did the book tell you that you ignored?" Every miss, plus three to five core items, goes into `review/queue.md`. |
| `/grade problem CHAPTER_NUMBER` | Scores a chapter's design problem against the design-problem rubric, with specific textual evidence for every score. |
| `/grade mock MOCK_NUMBER` | Scores a mock interview against the same rubric, with the same evidence. |
| `/review` | Pulls due items from the retrieval queue, quizzes you on them cold, and updates their intervals. |
| `/review exam` | Runs the cumulative exam (§7). |
| `/interview CHAPTER_NUMBER` | Runs a chapter's design problem with Claude as the interviewer, who reveals requirements only when you ask. |
| `/interview mock MOCK_NUMBER` | Runs a mock interview the same way. |
| `/close CHAPTER_NUMBER` | Verifies that every phase is done, records actual hours, logs any slip, tags spine chapters, publishes the reference one-pager, and hands off to the next chapter. |

Replace the following:

- `CHAPTER_NUMBER`: the chapter number, from 1 to 14. For `/grade problem`
  and `/interview`, use a chapter that has a design problem (§6).
- `MOCK_NUMBER`: the mock interview number, from 1 to 8.

### Rubric

The design-problem rubric, in `.claude/rubrics/design-problem.md`, scores
five dimensions from 1 to 5, and every score needs textual evidence. The
dimensions are the following:

1. Requirements clarification: were constraints and scale established first?
2. Data model and access patterns: are they driven by reads and writes, not
   by habit?
3. Failure modes: were they named before components, not after?
4. Tradeoff reasoning: were alternatives considered and rejected with
   reasons?
5. Estimation: are the numbers sane and stated explicitly?

### Spaced repetition

The `review/queue.md` file holds the retrieval items. Its header is the
single source of truth for the item format and the interval rules; this
section only summarizes them.

Items come from the following sources:

- Misses in `/quiz`
- Three to five core items for each chapter, which `/quiz` adds whether you
  hit or missed them, so that a clean chapter still gets reviewed
- Questions you fumbled in the explain conversation, which you add from the
  debrief
- Anything that `/grade` finds materially wrong

Corrections that you make during the reread aren't tracked separately,
because the quiz tests whether they stuck.

Each item carries an answer key: a `ref`, which is the chapter and a heading
from `notes/chNN.md`, and a one-line `key` in your own words. That way,
`/review` scores against your corrected understanding rather than Claude's
memory of the book.

Intervals count cycles. A cycle is a chapter number, and the interview weeks
are cycles 15 through 18. The scheme is Leitner-style: a miss returns next
cycle, and a hit raises the item's interval from 1 to 2 to 4 cycles. A hit
at interval 4 graduates the item. Graduated items stay in the file for the
cumulative exam.

### Citations

DDIA doesn't number its sections, and Claude's knowledge of the book is
mostly of the 1st edition, whose chapter numbers and content differ. Each
`notes/chNN.md` file is organized under the 2nd edition's headings, copied
from the book. Claude cites only a chapter plus a heading from that file,
never the notes under the heading. When Claude isn't sure where something is
covered, it says so, and when Claude and the book disagree, the book wins.

### Visuals

Reference one-pagers are the review tool. For each chapter, the `/close`
command publishes a visual one-pager as a shareable artifact: the mechanism
drawn properly, its failure modes, and a tradeoff table. Claude builds each
one only from your notes, never from its memory of the book, so that review
never drills Claude's errors. You consult the one-pagers during `/review`.

## 11. Claude's role

The `CLAUDE.md` file is the load-bearing configuration. Without it, Claude
defaults to explaining things immediately, which substantially reduces
learning. That file is the authoritative text. In short, it instructs Claude
to do the following:

1. Withhold explanations until after an attempt, with a hint ladder (`hint`,
   then `unstuck`) for when you're stuck mid-build.
2. Grade honestly, with quoted evidence, and hold scores under pushback.
3. Never write build code anywhere in `builds/`. A deny rule in
   `.claude/settings.json` backs this up.
4. Cite the book as a chapter and a heading from `notes/chNN.md`, and defer
   to the book over its own memory.
5. Respect the closed-book phases.
6. Let the schedule slide instead of cutting a phase.

## 12. Risks

The following table lists the main risks and how the plan mitigates them:

| Risk | Mitigation |
|---|---|
| Build debt compounds: a skipped chapter 6 build blocks chapter 7. | Nothing is skipped. A spine cycle doesn't close until its MVP is done, and the scope note (§5) has you build what the next chapter needs first. The schedule slides instead. |
| With no deadline, the plan drifts indefinitely. | The `/close` command logs actual hours and slips every cycle, and you reset the budgets after chapter 3, so the projected end date stays honest. |
| Per-section recall quietly turns into note-taking with the book open, because recall is uncomfortable. | Recall comes first, before the fun part (the build). The `/quiz` command is closed-book and closed-notes, so transcribed notes show up immediately as a bad session. |
| Chapter 10 (Raft) overruns badly. | You settle its scope in its scope note before the chapter starts, and the schedule slides instead of the build shrinking. |
| Grading drifts toward encouragement over time. | Rubrics demand textual evidence for every score. A score changes mid-session only when Claude misread text written before the grade. Claude records scores in `PROGRESS.md`, so you can read them as a trend. |
| The explain conversation stays comfortable: a polite listener doesn't push, so the gaps never surface. | Ask them to interrupt whenever they're lost. A debrief with no fumbled questions is a warning that the conversation stayed shallow, not proof that the chapter is solid. |
| Claude corrects toward the 1st edition, or invents a citation. | Claude cites only headings in `notes/chNN.md`. The `/quiz` command draws its questions from your notes, not from Claude's memory of the book. Corrections made without the book open are tagged `verify`. The book outranks Claude. |
| Motivation decays around chapters 9 and 10, the hardest stretch. | These are also the highest-payoff chapters, and because the spine compounds, quitting there leaves a visibly unfinished system. |

## 13. Non-goals

The plan deliberately leaves out the following:

- Production-quality code. Every build is a teaching artifact and should
  look like one.
- Supplementary papers on the first pass. Paper follow-ups (Raft, Dynamo,
  Bigtable, Spanner) are optional extensions after chapter 14.
- System design topics that DDIA doesn't cover, such as content delivery
  networks (CDNs), API gateway design, and mobile sync. Those are gaps to
  close after the book, not during it.
- Public writing. The debriefs are working notes for the learner, not
  publication.
