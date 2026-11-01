# Contributing to Tarkov Ammo Chart

Thanks for helping make Tarkov Ammo Chart, the free ammo and armor chart for Escape from Tarkov, better. Bug reports, model improvements with sources, translations, docs and code are all welcome.

## Before you start
- Search [issues](https://github.com/MiddleGiraffe/tarkov-ammo-chart/issues) and [Discussions](https://github.com/MiddleGiraffe/tarkov-ammo-chart/discussions) first.
- For anything bigger than a small fix, open an issue so we can agree on the approach before you write code.

## What Tarkov Ammo Chart will not become
These are not up for discussion, so please do not spend time on them:
- No reading of the game's memory, files or network traffic, no overlay drawn inside the game.
- No datamined or unreleased content: only values for rounds that are live in the current game version.
- No buying or selling for the player, no automation.
- No account, no cloud sync, no telemetry, no ads.
- No claim that Tarkov Ammo Chart is "undetected", "ban-proof" or approved by Battlestate Games.

## Reporting a bug
Use the **Bug report** template. The most useful things to include: the Tarkov Ammo Chart version, operating system, PvP or PvE, the round and the value that looks wrong, what you saw and what you expected. *Settings → Copy diagnostics* fills most of it and contains no account names.

## Development setup
```bash
git clone https://github.com/MiddleGiraffe/tarkov-ammo-chart
cd tarkov-ammo-chart
# app source lives in /app (Tauri 2 + Rust + TypeScript)
npm install
npm run tauri dev
```

## What a good pull request looks like
- One topic per PR, with a short description and a linked issue.
- **Effectiveness or shots-to-kill model**: explain the formula, link a source (patch notes, a published test) and show before / after for five rounds.
- **Data**: ammo stats, barters and prices come from tarkov.dev; fix them there and add a local override here only while the fix is pending, with the game version.
- **Chart**: keep one accent; selection and highlights use the accent, everything else stays grey.
- **UI** changes follow `design/DESIGN.md`: Big Shoulders Display for headlines and numbers, Hanken Grotesk for the UI, near-black surfaces with one cyan accent `#4fd1ff`, 12 px radii, no gradients, no emoji in the UI. Re-render the screenshots with `python design/render.py .`
- No new network requests without discussion. Automatic requests are only game data and prices from tarkov.dev and the update check.
- Update `CHANGELOG.md` under **Unreleased**.

## Game data
Ammo stats, barters and prices come from the community API at tarkov.dev; please report data errors there. The effectiveness score and shots-to-kill are this project's simplified models and say so in the UI.

## Code of conduct
Be kind, assume good intent, keep discussions about the work. No cheat requests, no links to cheats, no harassment of other players or of the game's developers.

By contributing you agree that your contribution is licensed under the MIT License.
