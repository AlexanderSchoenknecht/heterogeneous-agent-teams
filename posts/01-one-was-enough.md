# I hired a team of local models. Most days, one was enough.

A well-equipped single model matched our three-model team on most tasks, in less time. The team may still pay off on long work that splits, and that is what we test next.

## Three models, each with its own harness

The team runs at home on two PCs: one with a 16 GB card, one with four older cards and 48 GB between them. Three open models hold the main seats:

- **Qwen4 35B-A3B:** fast all-rounder, usually the lead.
- **Qwen3.8 Flash-Next:** the larger, slower thinker.
- **Inkling 2 Mini:** a different model family, used as the checker and the creative seat. We run a version with its refusals removed.

Each model family gets its own harness: prompt, sampling settings, thinking rules, tools and limits. In a team job, two models answer independently and a third compares them. Larger jobs are split into pieces on a shared board.

## The harness made single models strong

Before we compared teams, we spent months fixing what surrounds the model. The biggest single jump came from a missing tool, not from a better model or a team.

| What changed | Model (unchanged) | Before | After |
|---|---|---|---|
| Calculator can open files | Qwen4 | 0 of 24 logs right, 697 s | 24 of 24, 136 s |
| Harness clean-up | Bonsai 27B | 15 of 20, 200 s | 20 of 20, 150 s |
| Harness tuned to the model family | Flash-Next | 51 of 64, 112 s | 54 of 64, 97 s |

The Flash-Next gain is small enough to be chance.

This matters for teams: the better one model already is, the less a second one can add.

## The team bought a second opinion and paid in time

Team scores were equal or slightly higher. No lead was large enough to rule out chance, and every one cost extra time.

| Test | Qwen4 alone | Team | Time per task, alone → team |
|---|---|---|---|
| 18 mixed everyday tasks, repeated | 50 of 54 (93 %) | 35 of 36 (97 %) | 78 s → 142 s |
| 25 multi-step Wikipedia questions (FRAMES), 2 runs | 21 and 21 | 22 and 23 | 157 s → 219 s |
| 20 hard search questions, 3 runs alone, 2 as a pair | 13.7 on average | 15.5 on average | 372 s → 566 s |
| 4 long list tasks | full marks | full marks | 1.3 to 4.6 times as long |

On the everyday tasks, Flash-Next alone scored 49 of 54 (91 %) at 117 s.

A team also holds two or three models in memory for one answer. We have not measured the electricity yet.

**The weak spot is the judge.** Two answers rarely disagreed, but when they did, the judge often failed to pick the right one. Those cases are too few for a reliable rate.

## The team did get faster

Team jobs now finish in a median of 511 s, against 909 s two weeks earlier, with about the same number of pieces per job (5.3 and 5.4). That compares 15 recent jobs with 39 earlier ones. They were real jobs with different questions, so it shows a direction, not a controlled result.

One repeated task points the same way: a small CAD edit took 1,375 s at first, then 267 to 476 s over five runs, all correct. A repeated web comparison showed no clear trend.

The changes in between mostly removed waste, such as models waiting for each other or two models picking up the same piece. We did not measure how much each change contributed.

## Where a team should earn its place

We expect a team to win on long work with several different stages. **This is our hypothesis, not a result.** On the list tasks we split so far, the split team was still slower than one model.

Three things could change that on longer jobs:

- **Splitting by strength:** one model researches the web, one searches the files and databases, one writes the plan. The time saved has to cover the checking.
- **Shared context:** findings go on a common board, so nobody has to hold the whole job in memory.
- **A creative seat:** a different model family brings ideas the others don't have. On ten questions the two strong models had failed, Inkling got three right.

## What we got wrong

- **Our grading had bugs.** Two of five graders for the list tasks marked correct answers wrong because of a footnote. We had already explained the "errors" and had to withdraw that.
- **Correction, 27 December 2026.** We checked our grading again. A small model had marked "gold" wrong where the solution said "yellow", and one number check read the working instead of the final line. Qwen4 alone goes from 48 to 50 of 54 on the everyday tasks and from 20 and 20 to 21 and 21 on FRAMES. The team goes from 22 and 22 to 22 and 23. Its lead gets smaller and the conclusion stays the same.
- **A tool never worked.** Models called the code runner 168 times during tests and got nothing back. We had been comparing teams with a broken tool.
- **Our "team" was often one model.** In one full test, 11 of 19 plans had a single task.
- **Other jobs got in the way.** Scheduled work on the same card caused time-outs that looked like model failures.

## Limits of these numbers

- The test sets are small, with one to three runs each. Qwen4 alone gave a different result on 6 of 20 hard questions between two runs.
- We compared at similar time limits, not at equal memory, tokens or electricity.
- The models are compressed builds on home hardware. The results describe those builds, not the model families.
- Some tests come from our own work and were written by us.
- Long multi-stage jobs have not been scored against known answers yet.

Published research points the same way. One [study of agent teams](https://arxiv.org/abs/2512.08296) found results from 81 % better to 70 % worse than a single agent, depending on whether the task could be split.

The scores per run are in the [results file](../data/team-tests-2026-12.csv).

## Corrections

- **2026-12-25:** the time range for the four long list tasks is 1.3 to 4.6 times as long, not 1.3 to 4.8. The first version compared one task with the wrong model's time.
