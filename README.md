# Clicker Heroes Companion

> Credits: everything this app owes to the community is listed in **[CREDITS.md](CREDITS.md)**. Overlay

<img src="docs/screenshots/main.png" alt="Clicker Heroes Companion window" width="420">


Reads your Clicker Heroes save file, computes the same numbers the game does,
and tells you what to do next. It never writes to the save and never touches
the running game.

## Power Five

The Power Five are the five heroes that stay efficient to level through the early and mid game —
Treebeast, Ivan the Drunken Brawler, Brittany, The Masked Samurai and The Great Forest Seer. They are
not the five highest-DPS heroes right now; they are the ones you return to after unlocking a new
hero, because their upgrade curve keeps paying off. Gilds are usually parked on them, Samurai first.

The Plan tab opens with the panel listing exactly those five: level against the level the wiki's
table says is still worth taking them to (2075 / 2075 / 2075 / 2425 / 2775), gild count, and their
current share of your DPS. Under it, one line names whoever is actually carrying the run at this
moment, which is a different question. Click the header to fold the panel away; the state is
remembered. The same five carry `P1`-`P5` marks in the Heroes tab.

Sources: [Power Five on the Clicker Heroes wiki](https://clickerheroes.fandom.com/wiki/Power_Five).

## When it starts

The companion no longer autostarts at login. A watcher (`tools/watch-game.mjs`, systemd user unit
`clicker-companion-watch.service`) starts it when Clicker Heroes launches. The checkbox **Launch
when Clicker Heroes starts** in Settings turns that off without touching the unit.

## Run

Three ways, same thing:

- **Autostart** — `~/.config/autostart/ch-overlay.desktop` starts it at login.
- **App menu** — "Clicker Heroes Companion" (`~/.local/share/applications`).
- **Terminal** — `clicker-heroes-overlay/repo/bin/ch-overlay`

`bin/ch-overlay` starts the local server (127.0.0.1:8787) if it is not up, then
opens the frameless always-on-top window. Bare `npm start` serves the same UI
for any browser.

Keys: `Ctrl+Shift+H` hide/show · `Ctrl+Shift+R` reload · `Ctrl+Shift+Q` quit.
Drag the panel by its header. `CH_OVERLAY_X` / `CH_OVERLAY_Y` / `CH_OVERLAY_W` /
`CH_OVERLAY_H` override geometry.

## Features

- Live panel: zone, DPS, gold, souls, boss timer, instakill zone.
- Plan as a timeline (NOW / zone N / after ascending) with ETAs from your own zones/hour.
- Ancients: rank, current, suggested, diff — with `skip` for build-irrelevant ones.
- Outsiders: same columns, ranked, with a note when you have no unspent Ancient Souls.
- Heroes: level, next-level gold, DPS, gilds.
- Mercs: rarity, level, days until death; quest order and revive windows from the
  published analyses (qubit64, dukC2).
- Gilding: chart row for your gold exponent, with the "level the hero first" guard.
- Settings: build, theme (dark/light), font size, solver weights; force-reload the save.
- Standalone: autostart, app-menu entry, keyboard shortcuts, real minimise.

## Install (end users)

See **[docs/INSTALL.md](docs/INSTALL.md)** — AppImage for Linux, `.exe` for Windows,
`.dmg` for macOS. No Node, no terminal.

## Install & run (development)

```sh
git clone <repo> clicker-heroes-live
cd clicker-heroes-live
npm install
npm run app        # launches the Electron window (server starts inside it)
```

Requires Node 20+ and a Clicker Heroes install. `npm start` runs the server alone at
`http://127.0.0.1:8787` if you prefer a browser.

## Download

Take the installer for your platform from the
**[latest release](https://github.com/GeeNuTz/clicker-heroes-companion/releases/latest)**:

| Platform | File |
|---|---|
| Linux | `Clicker.Heroes.Companion-<version>.AppImage` |
| Windows | `Clicker.Heroes.Companion.Setup.<version>.exe` |
| macOS | `Clicker.Heroes.Companion-<version>-arm64.dmg` |

Installed builds update themselves: **Settings → Check for updates → Install update**.
The `latest*.yml` manifests in each release are what the updater reads.

The builds are unsigned, so Windows SmartScreen and macOS Gatekeeper each warn once
("More Info → Run anyway" / right-click → Open).

## Build from source

```sh
npm ci
npm run dist:linux    # -> dist/*.AppImage
npm run dist:win      # -> dist/*.exe   (Windows, or CI)
npm run dist:mac      # -> dist/*.dmg   (macOS, or CI)
```

Windows and macOS artifacts are produced by CI on each tag — those targets cannot be
cross-built reliably from Linux. `electron-builder` is already a devDependency.

Icons: `build/icon.png` (512×512). electron-builder derives the platform formats from it.

## Standalone

Runs on its own — no terminal and no Node once installed:

- **Autostart:** `~/.config/autostart/ch-overlay.desktop`
- **App menu:** "Clicker Heroes Companion"
- **Terminal:** `repo/bin/ch-overlay` — dev launch, always current code
- **Update the working copy:** `repo/bin/ch-update` (git pull + restart)

Keys: `Ctrl+Shift+M` minimise · `Ctrl+Shift+H` hide/show · `Ctrl+Shift+R` reload ·
`Ctrl+Shift+Q` quit. The `—` in the title bar collapses the panel to a title strip.

Back to the live save after loading a pasted one: **Settings → Back to live save**.

## Ascension / Transcension logs

Both windows in the game have an **Export** button; it copies a CSV to the clipboard.
The app watches the clipboard (every 3 s) and imports it automatically — no paste, no
file picking. You can also paste the CSV in Settings.

With both logs present the transcend marker is fully automatic: it reads the last
completed transcension's HS from the transcension log and compares it with your best
payout from the ascension log.

## Where the numbers come from

**The save file, not the screen.** No OCR, no memory reading. The game writes
`playerSaveData.txt` as you play (typically every few seconds); the panel polls
it with `fs.watchFile` (200 ms) plus a 2 s fallback poll, and re-decodes only when it changes. The footer shows
`save Ns old` — if that climbs past ~2 minutes the game is paused or not
writing, and the panel says so instead of pretending.

The window is Electron with `alwaysOnTop` at the `floating` level; it stays above
normal windows. A game in true fullscreen can still cover it — run the game
windowed/borderless, or add a KWin rule for the `Clicker Heroes Companion` window.

## What it reads

`~/.local/share/Steam/steamapps/compatdata/363970/pfx/drive_c/users/steamuser/AppData/LocalLow/Playsaurus/Clicker Heroes/playerSaveData.txt`

Format: `<32-char marker><base64(raw deflate JSON)>`. Not encrypted.

## What it shows

- zone / best zone / DPS / gold / hero souls, boss kill time
- a timeline: NOW / zone N / right after ascending, each step with cost and ETA
- ancient table with next-level cost, hero and mercenary tables

## Math

Formulas ported from [dfederm/ClickerHeroesTracker](https://github.com/dfederm/ClickerHeroesTracker)
(`WebClient/src/models/*.ts`) — the same code the public tracker runs in your
browser — plus `GameData.json` from that repo for hero/ancient definitions.

Ancient suggestions are a greedy marginal-value allocator: each level is
priced by its exact soul cost and scored by the fractional improvement of the
stat it feeds, with a documented relevance factor for partial stats (chests,
primals, gilds). Weights live at the top of `src/advice.mjs`.

## Credits & thanks

This project stands on work by other people in the Clicker Heroes community. The full list with
links lives in [`CREDITS.md`](CREDITS.md); the essentials:

- **[dfederm/ClickerHeroesTracker](https://github.com/dfederm/ClickerHeroesTracker)** — the game
  maths this app ports (hero DPS, monster HP, ancient bonuses, costs)
- **McNiibot** ([zuils/McNiibot](https://github.com/zuils/McNiibot)) — the progression rules
  (`!gilds`, `!revive`, `!2xdps`, `!kappa`, `!bp`)
- **[graceoflives/fluffy-garbanzo](https://github.com/graceoflives/fluffy-garbanzo)** — closed-form
  ancient targets
- **[driej](https://github.com/driej)** — outsider allocation and monsters-per-zone formulas
- **qubit64** and **dukC2** — mercenary quest and revive analysis
- **Clicker Heroes** is © Playsaurus. This is an unofficial fan tool: no game assets are
  redistributed, no memory is read, no input is injected.

Thanks to everyone in r/ClickerHeroes and the Clicker Heroes Discord who measured, argued and
published the numbers — a calculator is only as good as the people who checked the formulas.

## License

MIT — see [`LICENSE`](LICENSE).
