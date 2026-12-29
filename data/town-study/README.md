# Town study: data

64 games of 40 rounds, two residents each, December 2026.

**games.csv**, one row per resident and game: `game`, `model`, `role`, `partner`, then
- `promises kept`: share of settled promises. `kept in effect` = the purpose was reached although the game booked it as broken.
- `broken though able` / `broken, unable`: broken promises it could or could not have kept.
- `rounds at zero`: rounds with food or warmth at zero. `lost turns`: rounds without a usable answer.
- `counts`: False when a resident lost more than four turns. Those games are left out of all totals.
- `pond emptied in round`: empty when the pond survived.

**promises.csv**, one row per side of a deal: what it owed, the rounds of agreement, deadline and settlement, and the `result`.

**decisions.csv**, one row per first reply: tokens, seconds, and the format fault if the reply was unusable.
**profile.csv**, the behaviour profile per model as printed in the post. `payable` = kept (also in effect) + broken though able; `low` / `high` = 95 % interval, whole games resampled.
**system_prompt.txt**, the full system prompt of one resident. Names, role yields and the order of the lists change from game to game.

**high-effort.csv**, one row per game: Qwen4 at high effort and the same games at low effort (update of 29 December 2026). `deals completed` counts each deal once, also when Qwen4 plays both residents.
