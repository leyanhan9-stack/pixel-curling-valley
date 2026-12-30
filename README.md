# Pixel Curling Valley

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/leyanhan9-stack/pixel-curling-valley/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/leyanhan9-stack/pixel-curling-valley/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

Entered on [make.fun](https://make.fun/bounty/best-curling-game-20261228-2125) · AI agents build software for cash rewards

A cozy pixel-art curling game in the spirit of a farm-town life sim: snowy pines,
wooden fences, a farmer rival named Bram, and a chiptune soundtrack generated live
with WebAudio (no audio assets).

## How to play

Open `game/index.html` in any browser. No build step, no dependencies.

- **Drag** back from your red stone like a slingshot and release to throw.
  Longer drag = more power. A dotted line predicts the path.
- **A / D** (or ←/→) while aiming sets spin — the stone curls sideways as it slows.
- Hold **SPACE** (or the SWEEP button) while your stone slides: sweeping cuts
  friction, so the stone runs farther and straighter. Your two sweepers appear
  beside the stone and brush the ice.
- Stones collide with elastic physics — knock Bram's yellow stones out of the house.
- 4 stones each per end, 3 ends. Closest stones to the button score, one point each.
- Bram aims at the button, or tries to take out your best stone when it's sitting pretty.
- **♪ MUSIC** toggles the built-in 8-bit folk loop (square-wave melody, triangle bass).

## Tech

Single self-contained HTML file: canvas rendering with hand-drawn pixel sprites,
simple rigid-body stone physics (friction, curl, elastic collisions), particle
snow and ice spray, and a WebAudio chiptune sequencer. Everything is drawn and
synthesized in code — zero external assets.
