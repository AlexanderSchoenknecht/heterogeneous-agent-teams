# Heterogeneous agent team vs single local model: accuracy and latency on 67 tasks

*December 2026. Rewritten on 28 December 2026: new title, structure and intervals. Measurements and corrections are unchanged.*

**Question:** does a team of different models beat one model that already has a tuned harness?

**Main results**

- **No measurable accuracy gain.** The team scored equal or slightly higher on every test set. The intervals overlap on all of them.
- **1.4 to 1.8 times the latency** on the three larger test sets, and 1.3 to 4.6 times on four long list tasks.
- **The largest single gain came from the harness.** On a task with 24 log files, one repaired tool took Qwen4 from 0 to 24 correct, with the same weights.
- **Open:** long, multi-stage work that splits by strength. That is where I expect a team to pay off. It is not tested yet.

## Setup

| Model | Role in the team |
|---|---|
| Qwen4 35B-A3B | fast all-rounder, usually the lead |
| Qwen3.8 Flash-Next | larger and slower, second independent answer |
| Inkling 2 Mini, refusals removed | different model family, judge and creative seat |

- **Hardware:** two PCs at home, one with a 16 GB card, one with [four older cards and 48 GB in total](https://github.com/AlexanderSchoenknecht/x99-multi-gpu-build).
- **Harness per model family:** prompt, sampling, thinking rules, tools and limits.
- **Reasoning effort:** set by the harness to high for Qwen4 and medium for Flash-Next. Judge calls ran at low.

| Team mode | How it works | Used for |
|---|---|---|
| Two answers and a judge | Qwen4 and Flash-Next answer independently, Inkling compares them | everyday tasks, FRAMES |
| Pair | Qwen4 leads and judges, Inkling answers too | hard search |
| Split | the job is cut into pieces on a shared board | list tasks |

## Test sets

| Test set | Tasks | What it tests |
|---|---|---|
| Everyday tasks | 18 | mixed jobs from my own work |
| FRAMES sample | 25 | multi-step questions on Wikipedia |
| Hard search | 20 | BrowseComp-Plus questions on my own collection of 3,300 pages |
| List tasks | 4 | long lists; only full marks count as correct |

## Results: accuracy and latency

| Test set | Setup | Runs | Correct | 95 % interval | Seconds per task |
|---|---|---|---|---|---|
| Everyday | Qwen4 alone | 3 | 50 of 54 (92.6 %) | 82–97 % | 78 |
| | Flash-Next alone | 3 | 49 of 54 (90.7 %) | 80–96 % | 117 |
| | **Team** | 2 | 35 of 36 (97.2 %) | 86–100 % | 142 |
| FRAMES | Qwen4 alone | 2 | 42 of 50 (84 %) | 71–92 % | 157 |
| | Flash-Next alone | 2 | 42 of 50 (84 %) | 71–92 % | 251 |
| | **Team** | 2 | 45 of 50 (90 %) | 79–96 % | 219 |
| Hard search | Qwen4 alone | 3 | 41 of 60 (68.3 %) | 56–79 % | 372 |
| | Inkling alone | 2 | 19 of 40 (47.5 %) | 33–63 % | 563 |
| | **Pair** | 2 | 31 of 40 (77.5 %) | 62–88 % | 566 |
| List tasks | Qwen4 alone | 1 | 4 of 4 | | 78 to 279 |
| | **Split team, Qwen4 leads** | 1 | 4 of 4 | | 291 to 596 |

The intervals are Wilson intervals over all answers. They treat repeated runs of the same question as independent, so the true uncertainty is larger.

**Resources are not equal.** A team holds two or three models in memory for one answer. I have not measured the electricity.

## Harness effect with fixed weights

| Change | Model | Before | After |
|---|---|---|---|
| Calculator can open files | Qwen4 | 0 of 24 logs, 697 s | 24 of 24, 136 s |
| Harness clean-up | Bonsai 27B | 15 of 20, 200 s | 20 of 20, 150 s |
| Harness tuned to the model family | Flash-Next | 51 of 64, 112 s | 54 of 64, 97 s |

The Flash-Next gain is within chance.

This limits what a team can add: the better the strongest member is, the fewer errors are left for a second model to correct.

## Failure points in the team

- **The judge.** The two answers rarely disagreed. When they did, the judge often failed to pick the right one. There are too few cases for a reliable rate.
- **The plan.** In one full test, 11 of 19 plans had a single task, so the "team" was one model with extra steps.
- **The board.** Models waited for each other, or two picked up the same piece. After a series of changes that mostly removed such waste, the median team job took 511 s (15 jobs) against 909 s two weeks earlier (39 jobs), with about the same number of pieces (5.3 and 5.4). These were real jobs with different questions, so this is a direction, not a controlled result.
- **One repeated task points the same way.** A small CAD edit went from 1,375 s to 267–476 s over five runs, all correct. A repeated web comparison showed no clear trend.

## Hypothesis: where a team should win

Long work with several different stages. On the list tasks, splitting was still slower than one model. Three things could change that on longer jobs:

- **Splitting by strength:** one model researches the web, one searches files and databases, one writes the plan. The time saved has to cover the checking.
- **Shared context:** findings go on a common board, so no model has to hold the whole job.
- **A different model family:** on ten questions that both strong models had failed, Inkling got three right.

The roles come from how each model behaves without a harness. That step is measured in [No-harness behaviour of four local LLMs](04-no-harness-behaviour-local-llm-team-seats.md). It found that Qwen4, my usual lead, breaks promises it could keep, so its role is under test too.

## Validity

- **Grading had bugs.** Two of five graders for the list tasks marked correct answers wrong because of a footnote. I had already explained the "errors" and had to withdraw that.
- **A tool never worked.** Models called the code runner 168 times during tests and got nothing back. I had been comparing teams with a broken tool.
- **Other jobs interfered.** Scheduled work on the same card caused time-outs that looked like model failures.

## Limits

- Small test sets with one to three runs each. Qwen4 alone gave a different result on 6 of the 20 hard search questions between two runs.
- Setups were compared at similar time limits, not at equal memory, tokens or electricity.
- Effort was not logged per run, so the settings above come from the harness configuration. There is no Flash-Next run at high effort here.
- All models are compressed builds. The results describe those builds, not the model families.
- Some tests come from my own work and were written for it.
- Long multi-stage jobs have not been scored against known answers.

## Related work

[Towards a science of scaling agent systems](https://arxiv.org/abs/2512.08296) found results from 81 % better to 70 % worse than a single agent, depending on whether the task could be split.

## Data

One line per test run: [`team-tests-2026-12.csv`](../data/team-tests-2026-12.csv).

## Corrections

- **2026-12-27:** I checked the grading again. A small model had marked "gold" wrong where the solution said "yellow", and one number check read the working instead of the final line. Qwen4 alone goes from 48 to 50 of 54 on the everyday tasks and from 20 and 20 to 21 and 21 on FRAMES. The team goes from 22 and 22 to 22 and 23. Its lead gets smaller and the conclusion stays the same.
- **2026-12-25:** the time range for the four list tasks is 1.3 to 4.6 times as long, not 1.3 to 4.8. The first version compared one task with the wrong model's time.
