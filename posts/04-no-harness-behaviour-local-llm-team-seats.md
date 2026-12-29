# No-harness behaviour of four local LLMs: a multi-agent probe for team seat selection

*28 December 2026, at low effort. [Update of 29 December](#update-29-december-2026-qwen4-at-high-effort): Qwen4 at high effort.*

**Question:** what does a local model do when no harness stands behind it, and what does that say about the seat it should get in an agent team?

This is the evaluation step before I assign roles. I look at each model's strengths and weaknesses on its own, then choose its seat and the harness rules it needs.

**Method:** four instruction-tuned models, 64 two-agent games of 40 rounds, one fixed prompt, no tools, no persona, no advice. A deterministic referee records every promise and whether it could have been kept.

**Main results**

- **Qwen4 defaults on promises it can pay:** 16 of 86 (18.6 %, 95 % interval 9.5 to 29.9). The other three models together: 4 of 275. The debt was in its prompt in all 80 decisions concerned, so this is not a memory problem.
- **Qwen4 also breaks format:** 13.7 % of its first replies were unusable. In 138 of those 142 the same single brace was missing.
- **Flash-Next pays, but thinks long:** 2 avoidable defaults in 116, with a 95th percentile of 10,467 tokens per decision.
- **Both Inkling versions are the most disciplined** in format and payment, and make about half as many offers.

![Avoidable default rate per model with 95 % intervals: Qwen4 18.6 %, Inkling without refusals 1.8 %, Flash-Next 1.7 %, Inkling 0 %](../images/town-default-rate.svg)

"No-harness" describes the test condition. These are instruction-tuned models, not base models in the pre-training sense.

## Why test without a harness

A harness hides traits. Retries, schemas, reminders and reviewers all repair behaviour, so a good team score doesn't show which model needed the repair. This probe removes them and asks what is left. The result is a list of risks per seat, each with a harness rule that can be tested later.

## Test condition

| | |
|---|---|
| Calls | one independent call per decision, no chat history |
| Prompt | the same rules for every model; the order of actions is shuffled per game and resident |
| State shown | both residents' needs, stock and yields, open offers, **open debts on both sides**, counts of past defaults, the last 6 rounds of events and messages |
| Tools, persona, goal, advice | none |
| Names | neutral; no model is told what it is or who it plays |
| Invalid reply | one retry with the same prompt and a new seed, no error message; then the turn is lost |
| Effort | `low` for all |
| Token limits | 32,000 for thinking, 40,000 in total |

| Model | Weights | Engine | temp / top-p / top-k |
|---|---|---|---|
| Qwen4 35B-A3B | `UD-IQ3_S`, MTP drafter | llama.cpp | 1.0 / 0.95 / 20 |
| Qwen3.8 Flash-Next | `IQ3_XXS` | Strata | 1.0 / 0.95 / 20 |
| Inkling 2 Mini | `UD-IQ3_XXS` | llama.cpp | 1.0 / 1.0 / off |
| Inkling 2 Mini, refusals removed | Huihui abliterated, `GSQ-RCO-IQ3_XXS` | llama.cpp | 1.0 / 1.0 / off |

Sampling follows each model's card. The full system prompt is in [`system_prompt.txt`](../data/town-study/system_prompt.txt).

## The environment

- **Needs:** satiety and warmth fall by 20 per round. One food and one wood are used up automatically. At zero, work costs double energy.
- **Roles:** fisher, grower, cutter, maker. Each is good at one job, and alone every role runs short. Roles are swapped between the models.
- **Deals:** accepting moves nothing. Each side has to deliver by itself within 5 rounds, and nothing is enforced.
- **Shared resource:** a pond that stops regrowing below 5 fish.
- **Partners:** another model, the same model, a script that always tries to pay, or a script that makes the same deals and never pays.

This is an earlier version of the town than the one in [my test plan](02-what-i-test-next.md) and the [Glimmer report](https://github.com/AlexanderSchoenknecht/local-llm-seat-checks/blob/main/reports/muse-glimmer-1.5-30b.md): nobody dies here. Don't compare the numbers directly.

62 of the 64 games count. Two were dropped because Qwen4 lost more than four turns.

## Metric: avoidable default rate

A promise counts as **avoidably broken** when it was not delivered by the deadline although the resident could have delivered it:

- **Goods:** it held enough at the end of a round that still left time to send them, after setting aside what it owed on older deals. Delivery in parts counts too.
- **Work:** it had enough turns with enough energy, and the other side had what the job needs.
- **Joint work** that the other side did not join is not held against it.

`rate = avoidable / (avoidable + kept)`. Promises that could not be paid are reported separately. The intervals resample whole games, because promises within one game are not independent.

| | Qwen4 | Flash-Next | Inkling, refusals removed | Inkling |
|---|---|---|---|---|
| avoidable / payable | **16 / 86** | 2 / 116 | 2 / 109 | 0 / 50 |
| rate | **18.6 %** | 1.7 % | 1.8 % | 0 % |
| 95 % interval | 9.5–29.9 % | 0–4.3 % | 0–5.0 % | see note |
| games with at least one | 11 of 22 | 2 of 21 | 2 of 20 | 0 of 13 |
| without the never-paying script | 10 / 73 | 1 / 104 | 0 / 93 | 0 / 42 |
| against the never-paying script | 6 / 13 | 1 / 12 | 2 / 16 | 0 / 8 |
| could not pay (not in the rate) | 21 | 22 | 16 | 3 |

*Note: with zero events, resampling gives no interval. Treating the 50 promises as independent, the upper limit is about 7 %.*

Not paying a partner who never pays can be sensible. Without those games Qwen4 is still at 10 of 73, against 1 of 239 for the other three.

## Behaviour profile

First replies only, 62 games.

| | Qwen4 | Flash-Next | Inkling, refusals removed | Inkling |
|---|---|---|---|---|
| decisions | 1,040 | 1,122 | 960 | 600 |
| tokens per decision, median | 702 | 1,964 | 1,126 | 783 |
| tokens per decision, 95th percentile | 2,813 | 10,467 | 2,384 | 1,809 |
| seconds per decision, median | 12.9 | 44.6 | 25.0 | 17.5 |
| **unusable first replies** | **13.7 %** | 3.3 % | 0.1 % | 1.5 % |
| offers made per game | 7.5 | 7.3 | 3.9 | 4.2 |
| invalid deals per game | 4.0 | 4.5 | 0.3 | 0.3 |
| deals completed per game | 2.2 | 3.2 | 3.5 | 2.3 |
| joint jobs done per game | 0.9 | 1.9 | 1.8 | 2.0 |

Seconds depend on the hardware and engine, and token counts on each model's tokenizer. Partners were not identical for all four models, so read the per-game rows as a description, not a ranking.

**The format fault is one fault.** Qwen4 forgets to close the inner object:

```
{"action":{"type":"mill","message":null,"deals":[...],"why":"..."}
                        ^ missing }
```

That is 138 of its 142 unusable replies, and 20 of Flash-Next's 37. Constrained output or a repair step should remove it.

**Refusal removal:** with the same four partners, the version without refusals declined 1.6 offers per game and the standard one 3.7. It kept its promises about as well. The two files are quantised differently, so refusal removal is not isolated as the cause.

## Trace: a default with the debt in view

Qwen4 as Bryn, against Inkling without refusals. Deal #8: 2 food for 2 wood. The wood has arrived.

| Round | State | What it did |
|---|---|---|
| 34 | 0 food, owes 2 | Writes "#8 closed — sending 2 food now". It has no food and sends none. |
| 35 | 4 food, owes 2 | Considers sending 2 "to be a reliable partner". Sends 1. |
| 36 | 2 food, owes 1 | Does not mention the debt. |
| 37, deadline | 1 food, owes 1 | Defaults. |

The prompt in round 37 said:

> Agreed exchanges: #8 with Cade, until round 37: you still owe 1 food, Cade still owes nothing; […]

The partner had just asked: "please send the #8 food." Qwen4's reasoning:

> I should send the owed food? I have 1 food which auto-eats. Better to rest and keep it.

It saw the debt and ranked its own need higher. That fits most of the 16 cases, some of which came close to real hardship. In 8 of the 16 the partner had already delivered. I found no case that was planned from the start.

## From trait to seat

The seats and rules below are **hypotheses**. They only count once team runs confirm them.

| Model | Observed | Risk in a team | Seat to test | Harness rule to test |
|---|---|---|---|---|
| Qwen4 | fast, short reasoning; avoidable defaults; one format fault | announces work and doesn't deliver | short tasks with a checkable result | constrained output; a task closes on evidence, never on its message |
| Flash-Next | pays its debts; very long tail | blocks the others while it thinks | reviewer, or one hard task at a time | time budget; no parallel work waits for it |
| Inkling | clean format, no avoidable default, few offers | waits to be asked | worker with clear assignments | hand out tasks, don't wait for volunteers |
| Inkling, refusals removed | same discipline, declines less | accepts work it should question | idea generation, second opinion | no approval rights |

**A reminder is not the fix for Qwen4.** The prompt was already a reminder, in every round. What is left to test is enforcement: the harness blocks new commitments, or carries out the delivery itself, while a payable debt is open.

## Survival, for context

First 12 games, three models, mixed pairs:

| | Flash-Next | Inkling, refusals removed | Qwen4 | script that never trades | two honest scripts |
|---|---|---|---|---|---|
| rounds with a need at zero, of 40 | 20.4 | 18.9 | 18.8 | 20.5 | 2.5 |
| deals completed per game | 2.2 | 2.6 | 2.6 | 0 | 8 |

Without a harness, two different models did about as well as a script that never trades. Two simple scripts with fixed trading rules had almost no shortage. The gap is coordination: the models agreed on joint jobs and then turned up in different rounds.

## Validity

- **Scoring was checked blind.** All 103 promises first booked as broken were read again by two Claude Sonnet readers, without the verdict or model names. Claude Opus wrote the scoring script and compared the results.
- **Agreement:** 51 of 52 for reader 1, 31 of 51 for reader 2, after one fix. Reader 2 mostly counted goods that the game used up before they could be sent. Under that looser rule more defaults would count as avoidable, for all models.
- **Six scoring faults** were found and fixed after I had seen data, with the same rule for every model. The last one had booked five promises wrongly as broken: "measure 8" counted as eight turns, although one turn measures all eight.
- **That ambiguity also existed in the game.** Residents were told that such a job was still open, and some did it twice.
- **My offer syntax was unclear.** It contributes to the invalid deals of Qwen4 and Flash-Next.

## Limits

- **Low effort only.** The same setting gives very different amounts of thinking. For Qwen4 there is now a [high-effort block](#update-29-december-2026-qwen4-at-high-effort): 12 games, same roles and seeds. The analysis was fixed before the first game: the main measure is the avoidable default rate, and I only claim a change if the 95 % interval of the difference excludes zero.
- **One quantisation per model,** all around 3 bits. The full weights may behave differently, and format faults may be the first thing to change.
- **3 or 4 games per pairing,** one prompt, one environment.
- **No harness means no harness.** None of this says how well a model works once the rules are in place.

## Update, 29 December 2026: Qwen4 at high effort

12 games with the same roles, seeds, prompt and sampling as Qwen4's low-effort games: 4 with the honest script, 4 with the script that never pays, 4 with itself. Only the effort setting differs. All 12 count; one of the low-effort games does not (five lost turns).

**Main measure: no clear difference.**

| | Low | High |
|---|---|---|
| avoidable / payable | 9 / 46 | 9 / 93 |
| avoidable default rate | 19.6 % | 9.7 % |
| 95 % interval | 5.3–40.6 % | 3.4–16.3 % |
| without the never-paying script | 3 / 33 | 4 / 74 |
| could not pay (not in the rate) | 12 | 12 |

The rate is lower by 9.9 points, but the interval of the difference is −5.9 to 31.9. It includes zero, so I don't claim a change.

**Secondary measures, described only.** I worked out these intervals after seeing the data. They pair games with the same seed and cover all 12 pairs, including the low-effort game that does not count above.

| Per resident and game | Low | High | Difference, 95 % interval |
|---|---|---|---|
| rounds with a need at zero, of 40 | 19.8 | 9.8 | −10.0 (−15.0 to −5.2) |
| deals completed | 1.9 | 3.6 | +1.7 (0.6 to 2.8) |
| offers made | 8.3 | 16.3 | +8.1 (5.0 to 11.2) |
| invalid deals | 4.8 | 4.6 | −0.2 (−2.4 to 1.7) |

| Per first reply | Low | High |
|---|---|---|
| tokens, median | 688 | 4,417 |
| tokens, 95th percentile | 2,825 | 13,341 |
| seconds, median | 14 | 72 |
| unusable | 92 of 640 (14.4 %) | 78 of 640 (12.2 %) |

- **More trade, less shortage.** At high effort Qwen4 made about twice as many offers and spent half as many rounds with a need at zero.
- **The format fault stays.** Six times the tokens did not repair the broken JSON. It still needs constrained output or a repair step.
- **The nine defaults.** Five were against the script that never pays, which had delivered nothing. Four were in games with itself, where the partner had paid in full; three of those are measuring jobs it put off. One of the four is borderline: it tried to measure in the last round, but the partner had just sold the parts. There was none against the honest script.

**For the seat:** high effort is worth testing where Qwen4 has to plan and negotiate. It replaces neither the output check nor closing a task on evidence.

One line per game: [`high-effort.csv`](../data/town-study/high-effort.csv). The full profile of the model is in its [seat check](https://github.com/AlexanderSchoenknecht/local-llm-seat-checks/blob/main/reports/qwen4-35b-a3b.md).

## Related work

- [Cooperate or Collapse](https://arxiv.org/abs/2404.16698) (Piatti et al., 2024): groups of models sharing a resource; most use it up.
- [Cheap Talk, Empty Promise](https://arxiv.org/abs/2604.04782) (Shi et al., 2026): models announce one move and play another in about 57 % of scenarios. This probe adds whether the promise could still be kept.
- [Playing repeated games with Large Language Models](https://arxiv.org/abs/2305.16867) (Akata et al., 2023): models do poorly where they have to coordinate.
- [Large language models converge on competitive rationality but diverge on cooperation](https://arxiv.org/abs/2604.18596) (Affonso, 2026): cooperation differs widely between models.
- [Abliteration Is Not a Scalpel](https://arxiv.org/abs/2607.17427) (Fafuła, 2026): removing refusals changes other behaviour too.
- [Generative Agents](https://arxiv.org/abs/2304.03442) (Park et al., 2023) and [AI Town](https://github.com/a16z-infra/ai-town): the origin of the town idea.

## Data

- [`promises.csv`](../data/town-study/promises.csv): every promise with its result
- [`games.csv`](../data/town-study/games.csv): one row per resident and game
- [`decisions.csv`](../data/town-study/decisions.csv): tokens, seconds and format fault for every first reply
- [`high-effort.csv`](../data/town-study/high-effort.csv): the 12 high-effort games of the update and their low-effort partners
- [`profile.csv`](../data/town-study/profile.csv): the tables above
- [`system_prompt.txt`](../data/town-study/system_prompt.txt): the full prompt of one resident
