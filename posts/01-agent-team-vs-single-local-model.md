# Heterogeneous agent team vs single local model: accuracy and latency on 67 tasks

*December 2026. Rewritten on 28 December 2026: new title, structure and intervals. Measurements and corrections are unchanged. Updated on 30 December 2026: [Muse Glimmer in place of Inkling](#update-30-december-2026-muse-glimmer-in-place-of-inkling). [Conclusion](#conclusion-1-january-2027-one-model-per-question-a-team-for-parallel-work) added on 1 January 2027.*

**Question:** does a team of different models beat one model that already has a tuned harness?

**Main results**

- **No measurable accuracy gain.** The team scored equal or slightly higher on every test set. The intervals overlap on all of them.
- **1.4 to 1.8 times the latency** on the three larger test sets, and 1.3 to 4.6 times on four long list tasks.
- **The largest single gain came from the harness.** On a task with 24 log files, one repaired tool took Qwen4 from 0 to 24 correct, with the same weights.
- **For independent tasks the team multiplies throughput.** Three models writing at once gave about 2.9 times the output of one. See the [conclusion](#conclusion-1-january-2027-one-model-per-question-a-team-for-parallel-work).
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

## Update, 30 December 2026: Muse Glimmer in place of Inkling

**Question:** does the team gain from a stronger third model, and does it then beat its best member?

**Result:** with Glimmer the pair scored higher on hard search than with Inkling. It did not beat Glimmer alone, and took about 2.3 times as long.

### Setup

[Muse Glimmer 1.5 30B](https://github.com/AlexanderSchoenknecht/local-llm-seat-checks/blob/main/reports/muse-glimmer-1.5-30b.md) took over Inkling's place in the two team modes. Questions, time limits and team procedure are the same as in December. Qwen4 and Glimmer ran at high effort, Flash-Next at medium.

In the pair, both models start at once and the first answer is shown. The second model then gets three times the first one's time, or at least 240 seconds, within the overall limit. Qwen4 compares the two answers and writes the final one.

I set the rule before the runs: the team has an advantage only if both of its runs beat every single-model run.

### Hard search, 20 questions, limit 900 seconds

| Setup | Correct per run | Average seconds per run |
|---|---|---|
| **Glimmer alone** | **20, 19** | 111, 148 |
| Qwen4 + Glimmer | 18, 18 | 291, 311 |
| Qwen4 + Inkling (December) | 15, 16 | 540, 591 |
| Qwen4 alone (three runs in December, one now) | 14, 12, 15, 15 | 385, 388, 342, 309 |
| Inkling alone (December) | 11, 8 | 522, 604 |

- **No team advantage by the rule.** The pair is 7.5 points below Glimmer alone, with an interval of −20 to 0.
- **Glimmer against Inkling as the partner:** +12.5 points, interval 0 to 27.5. That points to the stronger partner but does not settle it.
- **The second answer added time, not accuracy.** The first answer was correct in 36 of 40 cases, and so was the final one. Comparing the answers repaired one question in the first run. In the second run it lost the same question, because Qwen4 left out the year that Glimmer had given.
- **Glimmer answered first in 34 of the 39 questions that got an answer.** In the second run, Qwen4 had no answer of its own in 8 of 20 when its time was up.
- **Qwen4 helped once clearly:** in the second run it answered a question on which Glimmer ran out of time.

### FRAMES questions

| Setup | Correct per run | Average seconds per run |
|---|---|---|
| 25 questions: Qwen4 + Flash-Next, Inkling judges (December) | 22, 23 | 207, 231 |
| 25 questions: Qwen4 + Flash-Next, **Glimmer judges** | 21, 21 | 229, 206 |
| 14 questions: Qwen4 + Inkling (December) | 9, 10 | 370, 400 |
| 14 questions: Qwen4 + **Glimmer** | 11, 11 | 226, 228 |

- **As the judge, Glimmer brought no measurable gain.** It judged at high effort, Inkling at low. The two answers disagreed in only 4 cases over both runs, and Glimmer picked the right one in 2.
- **As a partner it scored slightly higher,** by one or two questions per run. That can be chance.
- The 14 questions were chosen for an earlier comparison, and some of them are also among the 25. The two groups are not independent.

### What this means for the roles

- **Hard research goes to Glimmer alone.** A second model costs time there and has almost nothing left to correct.
- **A team needs tasks on which its best member still fails.** With 39 of 40 correct, Glimmer leaves no room for a team gain on this set. The test can't show whether a team helps on harder work.
- **Next:** roles by strength, with Qwen4 as the daily lead, Glimmer for research and Flash-Next as the judge, on tasks that single models still fail.

### Limits

- Two runs per team setup on 20 questions. The intervals resample the questions, and I calculated them after seeing the results.
- The December runs used an earlier state of my tools. As a check I repeated Qwen4 alone: 15 of 20, within its December range.
- One further run with Glimmer is not counted. The machine that serves the search tools dropped off the network, and 9 of 20 questions got no answer. I repeated the full run.
- Glimmer is newer than the benchmark. Asked the same 20 questions without tools, it got none fully right. That is no sign of memorised answers, but no proof either.
- Answers without an exact match were graded by Claude, by the final answer line only.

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

*Written before the [conclusion](#conclusion-1-january-2027-one-model-per-question-a-team-for-parallel-work) below, which covers independent tasks. Long work with several stages is still open.*

Long work with several different stages. On the list tasks, splitting was still slower than one model. Three things could change that on longer jobs:

- **Splitting by strength:** one model researches the web, one searches files and databases, one writes the plan. The time saved has to cover the checking.
- **Shared context:** findings go on a common board, so no model has to hold the whole job.
- **A different model family:** on ten questions that both strong models had failed, Inkling got three right.

The roles come from how each model behaves without a harness. That step is measured in [No-harness behaviour of four local LLMs](04-no-harness-behaviour-local-llm-team-seats.md). It found that Qwen4, my usual lead, breaks promises it could keep, so its role is under test too.

## Conclusion, 1 January 2027: one model per question, a team for parallel work

A team can mean two different things: several models on the same question, or several models on different tasks. My tests above cover mostly the first. My daily use is mostly the second, and the answer is not the same.

| Work | What I use | Why |
|---|---|---|
| One question | one model with a good harness | faster, uses less hardware, and no measurable loss in accuracy |
| A result where a mistake is costly | one model, plus a different model as checker | extra insurance, paid for in time |
| Several independent tasks | the team, one task per model | the work runs at the same time |

**One question: one model.** On the three larger test sets the team took 1.4 to 1.8 times as long, without a measurable gain in accuracy. The strongest member sets the limit: Glimmer alone got 39 of 40 on hard search, which left a partner almost nothing to correct. Improving the harness did more than adding a model. One repaired tool took Qwen4 from 0 to 24 of 24.

**Costly mistakes: add a checker.** A second model is insurance, not a guarantee.

- **It should be a different model.** On my 150 FRAMES questions, two runs of the same model shared more of their mistakes than two different models did on average. A different maker alone was not enough: Qwen4 and Flash-Next, both from the Qwen family, overlapped about as much as Glimmer and Flash-Next. All six runs missed the same 11 questions. I calculated this after seeing the results, from the [published scores](https://github.com/AlexanderSchoenknecht/local-llm-seat-checks/tree/main/data), and the gaps between the pairs of different models can be chance.
- **The choice of judge matters.** Between a right and a wrong answer, Flash-Next picked the right one in 57 of 70 cases, Glimmer in 45 and Qwen4 in 44.
- **Proof is better than a second opinion.** A test that runs, a source that can be opened or a measured dimension settles more than another model agreeing.

**Independent tasks: use the team.** While one model works, the next one is already on something else. This needs no benchmark, only models that don't slow each other down. On separate graphics cards they barely do: with [three writing at once](https://github.com/AlexanderSchoenknecht/x99-multi-gpu-build#what-i-learned), each kept 95 to 97 % of its speed, about 2.9 times the output of one model at a time. Three copies of one model would gain the same. Different models add a choice: each task goes to the one that suits it, and no model has to check its own work.

**Long jobs with several steps are in between.** Splitting the work by strength saves time, and checking and merging the parts costs some of it again. On my four list tasks the split team was still slower than one model. I expect it to pay off where the checks are part of the job anyway, as in quality control. I have not scored such jobs yet.

**How I work with it.** I talk to four local agents, each with its own voice, and they share one workspace that shows who is working on what and what is waiting for me. I hand out a task, move on to the next topic and come back when a result is ready, without touching the keyboard. This part is my experience, not a measurement. With several agents working at once, my own attention becomes the limit, so the shared workspace matters as much as the models.

The team did not make my answers measurably better. It lets me get more done at the same time.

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
