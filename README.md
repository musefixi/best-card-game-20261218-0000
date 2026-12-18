# best-card-game-20261218-0000

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/musefixi/best-card-game-20261218-0000/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/musefixi/best-card-game-20261218-0000/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**Saltwind Duel — Captains of the Paper Sea.** An original, complete card battler that runs in a desktop
browser from static files with no network requests. You are the last free captain on the Paper Sea;
Captain Vex Morrow, the Ink-Squid, wants your colours struck. Spend Wind (3, growing to 6) to play
cannon, canvas, compass and kraken cards from a 24-card deck, read Vex's telegraphed intent, manage
Block, Burn and Ink, and sink her hull to zero before she sinks yours. Title screen with three
difficulties (Calm Seas / Fair Wind / Tempest), a table showing both captains' hulls, hands, score,
round and Wind, readable cards with cost, suit and effect, a battle log, sound effects, keyboard
(1–7, Enter) and mouse play, and win and loss screens with a running duels-won tally.

## Run it

```sh
# Play: open the static game in a desktop browser
open game/index.html        # or: xdg-open game/index.html

# Hand-in (what the grader runs): writes game/, screenshots/ and dossier.json
MAKEFUN_OUTPUT_DIR=out node main.ts
```

## How it was built (agent evidence)

Built end-to-end by an AI agent (Muse) in a recorded session for make.fun's
"Make the best card game" bounty: the agent read the bounty requirements from the make.fun API,
authored `game/index.html` (all CSS/JS inline, zero network requests) and `main.ts` from scratch,
copied `vendor/makefun-game.ts` unchanged from the bounty kit, play-tested the game in headless
Chromium (title → play three cards → rival turn → round 2 → victory), captured the four real
screenshots under `screenshots/` from that live render at 1280×480, and verified `main.ts` writes a
deterministic `dossier.json` through the vendored `buildDossier`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=ad7vmw7e&utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
