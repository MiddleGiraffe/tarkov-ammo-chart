<div align="center">

<a href="https://github.com/MiddleGiraffe/tarkov-ammo-chart/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Tarkov Ammo Chart: free Escape from Tarkov ammo chart with penetration and damage and armor class bands">
</a>

<h1>Tarkov Ammo Chart: free ammo and armor chart for Escape from Tarkov</h1>

<p>
Tarkov Ammo Chart is a free, open-source desktop app for Windows, macOS and Linux that plots every Escape from Tarkov round by <b>penetration and damage</b> against the six <b>armor classes</b>, compares two rounds side by side and tells you whether a <b>trader barter</b> beats buying the ammo on the flea market.<br>
Pick a caliber, see what goes through, and stop bringing ball ammo to a class 4 fight.
</p>

<p>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-252c32?style=flat-square&labelColor=0f1215" alt="MIT license"></a>
<img src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-252c32?style=flat-square&labelColor=0f1215" alt="Windows, macOS and Linux">
</p>

<p>
</p>

<p>
<a href="#how-to-read-the-chart">Read the chart</a> ·
<a href="#one-caliber-at-a-time">Calibers</a> ·
<a href="#two-rounds-one-choice">Compare</a> ·
<a href="#armor-classes">Armor</a> ·
<a href="#barter-or-buy">Barters</a> ·
<a href="#download">Download</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/tarkov-ammo-chart-hover-rounds.gif" width="92%" alt="Tarkov ammo chart demo: hovering M855A1, M995, M61 and 7.62x54R BS shows penetration, damage and the armor class each goes through">

</div>

## At a glance

| | |
|---|---|
| **What it is** | An interactive ammo and armor reference for Escape from Tarkov: a penetration × damage chart with armor class bands, caliber tables, a two-round comparison, an armor class guide and an ammo barter calculator |
| **Price and license** | Free, open source under MIT. No account, no ads, no telemetry |
| **Platforms** | Windows 10 / 11, macOS 12+ (Apple Silicon and Intel), Linux (AppImage, .deb). Optional always-on-top window |
| **Main features** | Chart of every round with class bands · caliber tables with effectiveness against classes 1–6 · compare two rounds with shots-to-kill estimates · armor class guide · barter or buy calculator · PvP and PvE values · PNG and CSV export |
| **Where data comes from** | Ammo stats, barters and prices from the community API at tarkov.dev, for the game mode you pick |
| **Game interaction** | None. It never touches the game process or its files |
| **Alternative to** | Ammo chart images that go out of date after a patch, spreadsheets, the wiki's ammo tables |

Every number in the screenshots is an **example** for the mock-up; the app shows the current values for the current game version.

<a name="how-to-read-the-chart"></a>
## How to read the chart

Each dot is a round. **Right** means more penetration, **up** means more damage. The dashed lines are the six **armor classes**: as a rule of thumb, a round goes through a class reliably when its penetration is above ten times the class number (above 40 for class 4). So:

- **Top left**: hits hard, stopped by armor. Good against unarmored Scavs, bad against players in plates.
- **Bottom right**: goes through armor, less damage per hit. The usual choice against geared players.
- **Top right**: both, and usually expensive.

Hover any dot for its numbers and the highest class it goes through; click it for the detail card with armor damage, fragmentation, speed, price and where to get it.

<a name="one-caliber-at-a-time"></a>
## One caliber at a time

Filter by caliber to see the rounds for the gun you carry. The **Calibers** view lists them as a table with an effectiveness score against each class, from 0 (bounces) to 3 (goes through on the first hits).

<div align="center">
<img src="assets/gifs/tarkov-ammo-chart-filter-caliber.gif" width="88%" alt="Tarkov ammo chart demo: filtering the chart to 5.56x45, 7.62x39 and 7.62x51">
</div>

<div align="center">
<img src="assets/screenshots/tarkov-5-56-ammo-chart-armor-class.png" width="92%" alt="Tarkov 5.56 ammo chart: M855, M856A1, M855A1, M995, SSA AP and Mk 255 with effectiveness against armor classes 1 to 6">
</div>

<a name="two-rounds-one-choice"></a>
## Two rounds, one choice

**Compare** puts two rounds side by side: penetration, damage, armor damage, speed and price, with the better value highlighted, plus an estimate of **shots to kill** through each armor class. The model is simple on purpose (thorax hit, fresh armor, no misses); use it to compare rounds, not to predict a fight.

<div align="center">
<img src="assets/screenshots/tarkov-ammo-compare-m855a1-vs-m995.png" width="92%" alt="Tarkov ammo comparison: M855A1 versus M995 with penetration, damage, armor damage, speed, price and shots to kill by armor class">
</div>

<a name="armor-classes"></a>
## Armor classes

The **Armor** view turns the chart around: for each class from 1 to 6, what it stops and the cheapest common rounds that go through it at full durability. Damaged armor lets weaker rounds through; switch the effectiveness model to *Detailed* in Settings to count durability.

<div align="center">
<img src="assets/screenshots/tarkov-armor-class-chart.png" width="92%" alt="Tarkov armor class chart: classes 1 to 6 with the rounds that go through each">
</div>

<a name="barter-or-buy"></a>
## Barter or buy?

Traders sell many rounds for items instead of roubles. **Barters** prices the items at today's flea market value and tells you how much the barter saves (or costs) against buying the same rounds, for your trader loyalty levels. Change the number of trades and the totals follow.

<div align="center">
<img src="assets/gifs/tarkov-ammo-barter-or-buy.gif" width="88%" alt="Tarkov ammo barter calculator demo: raising the number of M995 barters from 1 to 3 and the saving against the flea market">
</div>

## Screens

<table>
<tr>
<td width="33%"><img src="assets/screenshots/tarkov-ammo-chart-penetration-damage.png" alt="Tarkov ammo chart penetration and damage"><br><sub><b>Chart.</b> Every round, six classes.</sub></td>
<td width="33%"><img src="assets/screenshots/tarkov-5-56-ammo-chart-armor-class.png" alt="Tarkov caliber ammo table"><br><sub><b>Calibers.</b> Effectiveness 0–3.</sub></td>
<td width="33%"><img src="assets/screenshots/tarkov-ammo-compare-m855a1-vs-m995.png" alt="Tarkov ammo comparison"><br><sub><b>Compare.</b> Two rounds, one choice.</sub></td>
</tr>
<tr>
<td width="33%"><img src="assets/screenshots/tarkov-armor-class-chart.png" alt="Tarkov armor class chart"><br><sub><b>Armor.</b> What stops what.</sub></td>
<td width="33%"><img src="assets/screenshots/tarkov-ammo-barter-calculator.png" alt="Tarkov ammo barter calculator"><br><sub><b>Barters.</b> Barter or buy.</sub></td>
<td width="33%"><img src="assets/screenshots/tarkov-ammo-chart-settings-pve.png" alt="Tarkov ammo chart settings with PvP and PvE"><br><sub><b>Settings.</b> PvE, model, export.</sub></td>
</tr>
</table>

<a name="download"></a>
## Download

| Platform | File | Notes |
|---|---|---|
| Windows | [`TarkovAmmoChart-Setup-1.0.0-x64.exe`](https://github.com/MiddleGiraffe/tarkov-ammo-chart/releases/latest/download/tarkov-ammo-chart.zip) | Installer; portable zip on the release page |
| macOS | [`TarkovAmmoChart-1.0.0-universal.dmg`](https://github.com/MiddleGiraffe/tarkov-ammo-chart/releases/latest/download/tarkov-ammo-chart.zip) | Apple Silicon and Intel |
| Linux | [`TarkovAmmoChart-1.0.0-x86_64.AppImage`](https://github.com/MiddleGiraffe/tarkov-ammo-chart/releases/latest/download/tarkov-ammo-chart.zip) | `.deb` on the release page |
| winget | `winget install TarkovAmmoChart.TarkovAmmoChart` | After the package is accepted |

About 20 MB. Downloads come only from [GitHub Releases](https://github.com/MiddleGiraffe/tarkov-ammo-chart/releases), with SHA-256 checksums, built by GitHub Actions from the tagged source.

### Quick start

1. Open the app and pick **PvP or PvE**.
2. Click your caliber above the chart.
3. Hover the rounds, compare the two you can afford, and check **Barters** before you buy.

## Tarkov Ammo Chart vs the other ways

At the time of writing; check each option yourself, they change.

| | Tarkov Ammo Chart | Ammo chart images | Wiki ammo tables | Spreadsheets |
|---|:---:|:---:|:---:|:---:|
| Price | Free, MIT | Free | Free | Free |
| Updates after a patch | ✅ from live data | ❌ until redrawn | ✅ | By hand |
| Interactive chart with class bands | ✅ | Static | ❌ | ❌ |
| Compare two rounds | ✅ | ❌ | ❌ | By hand |
| Barter vs flea price | ✅ | ❌ | ❌ | By hand |
| PvE values | ✅ | Rarely | ✅ | Varies |
| Open source | ✅ | n/a | n/a | n/a |

## Use cases

**Tarkov ammo chart for the new season.** Open the chart after a patch; it shows the current values.

**Best 5.56 ammo in Tarkov.** Filter to 5.56x45 and compare M855A1 and M995 for your budget.

**What ammo goes through class 4 armor?** Open Armor, class 4.

**Tarkov ammo barters.** Check Barters before buying rounds on the flea market.

**Second-screen reference.** Turn on *Always on top* and keep the chart next to the game's trader screen.

<a name="faq"></a>
## FAQ

<details><summary><b>What is the best ammo in Tarkov?</b></summary>

There is no single best round: it depends on your gun's caliber, the armor you expect and your budget. Rounds to the right of the class 4 or class 5 line go through most player armor; rounds high on the chart hit harder against unarmored targets. Filter by caliber and compare the two you can afford.
</details>

<details><summary><b>What penetration do I need for class 4 armor?</b></summary>

As a rule of thumb, penetration above 40 goes through class 4 reliably at full durability; the higher above 40, the better. Damaged armor lets lower penetration through. The Armor view lists rounds for each class.
</details>

<details><summary><b>Are the numbers up to date?</b></summary>

The app loads ammo stats, barters and prices from the community API at tarkov.dev for the game mode you pick, which players update after each patch. The screenshots in this repo show example values.
</details>

<details><summary><b>How is "shots to kill" calculated?</b></summary>

With a simple model: a thorax hit, fresh armor of the given class, no misses. It is good for comparing two rounds, not for predicting a real fight, where durability, distance and hit location change everything.
</details>

<details><summary><b>Does it work for PvE?</b></summary>

Yes. Pick PvE in Settings; values and prices follow that mode.
</details>

<details><summary><b>Can I get banned for using it?</b></summary>

It doesn't touch the game in any way: no memory, no files, no overlay drawn in the game, no input. It is a reference in a separate window.
</details>

<details><summary><b>Is it free? Does it collect data?</b></summary>

Yes, free and open source under MIT. No account, no ads, no telemetry. It goes online only for game data, prices and the update check.
</details>

## Roadmap

- [x] Chart with armor class bands, caliber tables, compare, armor guide, barters
- [x] PvP and PvE, PNG and CSV export, always-on-top window
- [ ] Detailed model with armor durability and armor material
- [ ] Gun picker: choose a weapon and see only its calibers
- [ ] Ammo history: how a round changed between patches
- [ ] More interface languages

## Built with

<p>
<img src="https://img.shields.io/badge/Tauri-2-252c32?style=flat-square&labelColor=0f1215&logo=tauri&logoColor=e8edf1" alt="Tauri">
<img src="https://img.shields.io/badge/Rust-core-252c32?style=flat-square&labelColor=0f1215&logo=rust&logoColor=e8edf1" alt="Rust">
<img src="https://img.shields.io/badge/TypeScript-UI-252c32?style=flat-square&labelColor=0f1215&logo=typescript&logoColor=e8edf1" alt="TypeScript">
<img src="https://img.shields.io/badge/data-tarkov.dev-252c32?style=flat-square&labelColor=0f1215" alt="tarkov.dev API">
</p>

## Contributing

Bug reports, model improvements with sources, and translations are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Security issues go through [SECURITY.md](SECURITY.md).

<a href="https://star-history.com/#MiddleGiraffe/tarkov-ammo-chart&Date"><img src="https://api.star-history.com/svg?repos=MiddleGiraffe/tarkov-ammo-chart&type=Date&theme=dark" width="600" alt="Tarkov Ammo Chart star history"></a>

<a href="https://github.com/MiddleGiraffe/tarkov-ammo-chart/graphs/contributors"><img src="https://contrib.rocks/image?repo=MiddleGiraffe/tarkov-ammo-chart" alt="Tarkov Ammo Chart contributors"></a>

## License and disclaimer

MIT, see [LICENSE](LICENSE).

Tarkov Ammo Chart is an independent fan project. It is **not affiliated with, endorsed or sponsored by Battlestate Games**. Escape from Tarkov and Battlestate Games are trademarks of Battlestate Games Limited; ammo, item and trader names are used to identify the content of the game. Data comes from the community project tarkov.dev, which is not affiliated with this project. Effectiveness scores and shots-to-kill are simplified estimates.

<div align="center">
<br>
<p>If Tarkov Ammo Chart helped you pick the right round, <b>⭐ star the repo</b> so other players can find it.</p>
<sub>Keywords: tarkov ammo chart, escape from tarkov ammo chart, tarkov best ammo, tarkov armor class, tarkov penetration chart, tarkov 5.56 ammo, tarkov 7.62 ammo, tarkov ammo barters, tarkov ammo compare, tarkov pve ammo</sub>
</div>

---

Reviewed with [Claude](https://claude.ai) — the AI assistant from Anthropic.
