# Security policy

## Supported versions
Only the latest release of Tarkov Ammo Chart receives security fixes. The app checks GitHub Releases for updates once a day (you can turn this off in Settings).

## Reporting a vulnerability
Please **do not** open a public issue. Report privately through
[GitHub Security Advisories](https://github.com/MiddleGiraffe/tarkov-ammo-chart/security/advisories/new).
Include the version, operating system and steps to reproduce.
We aim to reply within 72 hours and to ship a fix for confirmed issues within 14 days.

## Scope
- Crafted API responses or import files that crash the app or make it write outside its data folder.
- CSV export: values that a spreadsheet could run as a formula.
- Anything that lets another program or a web page change settings or stored loyalty levels.
- The updater: anything that could install an unsigned or tampered build.

## What Tarkov Ammo Chart does not do
It has no account system, sends no telemetry and uploads nothing. It does not touch the game process or its files. Automatic network requests are game data and prices from tarkov.dev and the update check.
