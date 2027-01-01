# Heterogeneous agent teams on local hardware

**The framework is the asset, not the brains.**

I run mixed teams of local LLMs on two PCs at home. I measure how each model behaves without a harness, assign its role from that, tune the harness per model family, and test whether the team beats its best single member.

## Results so far

- **Behaviour differs sharply between models.** Without a harness, Qwen4 broke 16 of 86 promises it could have kept. Three other models together broke 4 of 275. At high effort Qwen4 broke 9 of 93; against 9 of 46 in the same games at low effort, that is no clear change.
- **The harness can matter more than the model.** On one task, a repaired tool took the same model from 0 to 24 of 24.
- **A team has not measurably beaten one well-equipped model yet.** On 20 hard search questions, Qwen4 + Glimmer got 18 and 18, Glimmer alone 20 and 19, in less than half the time.
- **For independent tasks the team multiplies throughput.** Three models writing at once gave about 2.9 times the output of one. [Conclusion](posts/01-agent-team-vs-single-local-model.md#conclusion-1-january-2027-one-model-per-question-a-team-for-parallel-work): one model per question, a team for parallel work.

## Posts

### 1. Model behaviour without a harness

- [No-harness behaviour of four local LLMs: a multi-agent probe for team seat selection](posts/04-no-harness-behaviour-local-llm-team-seats.md) (28 December 2026)
- [Pre-registered tests: survival and verification behaviour without a harness](posts/02-what-i-test-next.md) (26 December 2026, published before the results)

### 2. Role and harness

- [Local LLM seat checks](https://github.com/AlexanderSchoenknecht/local-llm-seat-checks): benchmark and agent-task reports per model, in their own repo

### 3. Team against single model

- [Heterogeneous agent team vs single local model: accuracy and latency on 67 tasks](posts/01-agent-team-vs-single-local-model.md) (December 2026, updated 30 December with Muse Glimmer, conclusion added 1 January 2027)

## Applied work

[Designing a robot gripper with an AI agent](https://github.com/AlexanderSchoenknecht/fusion-cad-cam-agent-harness/tree/main/scara-robot-gripper) (1 January 2027): a CAD job in Autodesk Fusion with one agent (Claude) and me as the engineer. Who decided what, what the agent measured, and the eight mistakes it made, six of them caught by me.

## Hardware

[48 GB of VRAM on an old X99 board](https://github.com/AlexanderSchoenknecht/x99-multi-gpu-build): the four-card machine that runs two of the three main seats, with costs and speeds per model.

## Data

Scores behind the posts: [`data`](data).

## How I report

- Measured results come with their data. Hypotheses are labelled.
- Effort setting, quantisation and number of runs are part of the result.
- Mistakes stay in. Corrections are added with a date.

Found an error or tried it yourself? Please open an issue.

## Licence

Posts and data: [Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE). Use and adapt them as you like, with credit to Alexander Schoenknecht and a link to this repo.
