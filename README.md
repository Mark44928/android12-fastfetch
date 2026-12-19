# android12-fastfetch

[![CI](https://github.com/Mark44928/android12-fastfetch/actions/workflows/ci.yml/badge.svg)](https://github.com/Mark44928/android12-fastfetch/actions/workflows/ci.yml)
[![Pages](https://github.com/Mark44928/android12-fastfetch/actions/workflows/pages.yml/badge.svg)](https://github.com/Mark44928/android12-fastfetch/actions/workflows/pages.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Fastfetch](https://img.shields.io/badge/fastfetch-config-5e5ce6)
![Android 12](https://img.shields.io/badge/Android-12-3DDC84?logo=android&logoColor=white)
![Config version](https://img.shields.io/badge/config%20version-v1.3.0-blue)
![Termux](https://img.shields.io/badge/Termux-ready-000000?logo=termux)

A [Fastfetch](https://github.com/fastfetch-cli/fastfetch) config tuned for **Android 12 / Termux** and native **X11 Termux desktops** (XFCE, MATE, LXQt, …). It draws a fixed-width table with hardware, desktop, terminal, development, and system sections, then prints the color palette.

<p align="center"><i>Actual <code>fastfetch -c config.jsonc</code> run on the author's Android 12 Termux phone — fixed-width bordered table: hardware → desktop → terminal → development → system, with the Gruvbox palette at the bottom. Rendered with <a href="https://github.com/Mark44928/plusafetch/tree/main/scripts/ansi2png.py">plusafetch's <code>ptycapture + ansi2png</code></a> — numpy + Pillow, driven by a pty. Live state, not a template: RAM/battery/uptime drift between invocations.</i></p>

<img src="docs/fastfetch.png" width="900" alt="Fastfetch running in Termux — fixed-width bordered hardware/desktop/terminal/development/system table with penguin ASCII logo, Gruvbox palette below"/>
<img src="docs/fastfetch-data.png" width="900" alt="android12-fastfetch with the full data layout and no logo"/>
<img src="docs/fastfetch-minimal.png" width="900" alt="android12-fastfetch minimal preset"/>

<!-- screenshots -->

## Screenshots

![fastfetch render](docs/screenshot-term.png)

## What's included

- `config.jsonc` — the Fastfetch config (JSONC, comments allowed)
- `ascii.txt` — the penguin ASCII logo referenced by the config

## Requirements

- [fastfetch](https://github.com/fastfetch-cli/fastfetch) — **2.51.0 or newer** (JSONC config format); tested on 2.72.0
- A terminal with UTF-8, a Nerd Font, and truecolor for the icons and borders
- On Termux: `pkg install fastfetch` (or build from source)
- Optional, for the Desktop section: `xdpyinfo` (when missing, the X11 Backend row shows `Unknown` instead of failing)

> **Before 2.51.0?** The JSONC config format was not stable yet — upgrade with
> `pkg update && pkg upgrade fastfetch`, or fetch a release build from the
> fastfetch GitHub releases.

## Install

### Installer (backs up existing files)

```bash
bash install.sh              # fzf menu when available: full, minimal or SnakTUI
bash install.sh --minimal    # nine-row preset instead
bash install.sh --snaktui    # neon SnakTUI palette instead
bash install.sh --preset greenit  # any presets/*.jsonc (minimal, dracula, mono, greenit, bluney, yellen, snaktui)
```

The installer writes `~/.config/fastfetch/config.jsonc` and `~/ascii.txt`,
keeps timestamped backups of anything it replaces, and runs a render check.
It records both files in `$XDG_STATE_HOME/android12-fastfetch/installed.tsv`;
`bash install.sh --uninstall` removes them (or use `--keep-logo`).

### Manual

```bash
git clone https://github.com/Mark44928/android12-fastfetch.git
cd android12-fastfetch

mkdir -p ~/.config/fastfetch
cp config.jsonc ~/.config/fastfetch/config.jsonc
cp ascii.txt ~/ascii.txt

fastfetch
```

Fastfetch reads `~/.config/fastfetch/config.jsonc` by default. The config points the logo at `~/ascii.txt`, so keep that path or edit `logo.source`.

### Companion presets

`presets/minimal.jsonc` keeps the logo and Gruvbox key color but trims the
dashboard to nine rows (OS, kernel, uptime, packages, shell, terminal, memory,
disk, date). Run one without replacing your main config:

```bash
fastfetch -c presets/minimal.jsonc --pipe
```

Six more presets ship alongside it, each with matching logo tints: `dracula` (dark purple) and `mono` (grayscale) are variants of `minimal`; `greenit`, `bluney`, `yellen` and `snaktui` recolor it with their palettes:

```bash
fastfetch -c presets/dracula.jsonc --pipe
fastfetch -c presets/mono.jsonc --pipe
fastfetch -c presets/greenit.jsonc --pipe
fastfetch -c presets/bluney.jsonc --pipe
fastfetch -c presets/yellen.jsonc --pipe
fastfetch -c presets/snaktui.jsonc --pipe
```

### One-liner

```bash
mkdir -p ~/.config/fastfetch
curl -fsSL https://raw.githubusercontent.com/Mark44928/android12-fastfetch/main/config.jsonc -o ~/.config/fastfetch/config.jsonc
curl -fsSL https://raw.githubusercontent.com/Mark44928/android12-fastfetch/main/ascii.txt -o ~/ascii.txt
fastfetch
```

## Customize

- **Logo** — edit `logo.source` in `config.jsonc`. Set `"type": "builtin"` to use Fastfetch's built-in logos instead. `ascii.txt` is a penguin-style ASCII logo kept in `$HOME` (see its provenance note in [Notes](#notes-and-troubleshooting)).
- **Disk folders** — edit `"folders"` to match your storage. The default is `/data:/storage/emulated/0` (internal storage, works on every device); run `ls /storage` to discover an SD-card mount point like `/storage/0143-1A2B` and add it, colon-separated. The Disk row also draws a colored usage bar (`{size-percentage-bar}` + `percent.type: 3`, green below 30% / yellow 30–70% / red above 70%); adjust the `percent` thresholds or drop the bar placeholder if you prefer the plain `used / total (pct)` format.
- **Percent colors** — RAM, SWAP, Disk and Battery percentages are colored automatically by fastfetch (green/yellow/red against thresholds; for Disk the colors land on the usage-bar segments). Colors only show in an interactive terminal: `--pipe` disables colors by design, so gate/CI output is monochrome (the disk bar's block glyphs still print).
- **Colors** — the config uses Gruvbox hex values. Change the `{##...}` colors to match your theme.
- **Sections** — remove or comment out modules you do not need (for example `battery`, `gpu`, `localip`, `wifi`, `camera`, or `wm`). Detection-based modules that find nothing (e.g. `wifi` with Wi-Fi off, `camera` without cameras) skip their row silently — the table stays aligned either way.
- **Key width** — the cursor constants (`\u001b[47D`, `\u001b[47C`, …) assume a 47-column value block. If you change the labels or width, adjust those constants too.

## Notes and troubleshooting

- The config is **JSONC**: comments are allowed. Fastfetch accepts it, but strict JSON tools may not.
- **`--pipe` disables colors** (`fastfetch -h` says it outright): key accents, percent colors and the logo tint only appear in an interactive terminal. Use `--pipe` output for structure checks, and a real terminal (or `script -qc 'fastfetch -c config.jsonc' /dev/null`) to see colors.
- `$schema` is pinned to the **2.72.0 release tag** — bump it (and re-run `fastfetch`) when you upgrade fastfetch, so schema drift cannot silently invalidate the config.
- In a plain Termux shell only the **X11 Backend** row of the Desktop section prints `Unknown` — Session, Display, Themes and Icons all detect Android correctly (WindowManager, the framebuffer, the GTK themes). Wi-Fi, DNS and Local IP render everywhere. Delete the X11 Backend row if you never use Termux:X11; the command modules inside the config already gate themselves with `system` conditionals.
- The two GPU rows are intentional: **GPU** is the hardware model, **G-Driver** is the driver/version detail.
- The **Hardware** section (`RAM`, `CPU`, …) also renders correctly in plain Termux — only the *X11 Backend* row needs Termux:X11.
- The Terminal section's **Colors** row asks the terminal for its fg/bg colors (OSC 10/11). The Termux app answers those queries, so it renders in an interactive Termux session; under `--pipe` or other headless runs there is no terminal to answer and fastfetch skips the row (the config prints no dead placeholder either way).
- `xdpyinfo` comes from `x11-utils` on Debian/Ubuntu or the Termux X11 packages.
- Long values (CPU model, Terminal Font, Theme strings) can push past the 47-column value block and shift the right border — shorten the terminal font/theme values, or wrap them in a per-module `format` if your device shows misaligned rows.
- **`ascii.txt` provenance:** the penguin-style logo was assembled by the repo author from ASCII penguin art in the style of the classic `pingu`/`cowsay` lineage; it is a configuration asset covered by the repo's MIT license, not a stock fastfetch logo.
- The Disk row in the preview assumes the default `/data:/storage/emulated/0` mount points; your `disk` module will print differently if you add a custom `folders` entry.

## Changelog

### Config v1.3.0
- **New modules**, each verified to render on Android 12 / Termux:
  - `Device` (product name) and `Board` (SoC board name) in Hardware — they
    replace the `Chassis` row, which detects nothing on Android, where
    fastfetch silently skips the whole row
  - `Wi-Fi` (SSID · band · signal) and `DNS` beside `Local IP`, completing
    the network stack
  - `Camera` — one row per camera (back + front on the author's phone)
  - `Init` (init system, pid 1) — replaces the `Login` row, whose `users`
    module needs utmp, which Android/Termux does not have
- The old one-row **Uptime** section is now a **System** section
  (Uptime + Init); the section border colors are unchanged
- **Disk percent bar** — the Disk row draws a colored 10-cell usage bar
  (`{size-percentage-bar}` with `percent.type: 3`, thresholds 30/70);
  the old `- {filesystem}` suffix was dropped to keep the value at 42 of
  the 47 available columns. RAM/SWAP/Battery percentages were already
  auto-colored by fastfetch
- **Version row** uses the named `{project-name}`/`{version}` placeholders
  instead of the deprecated numeric ones
- **Go row** strips the `go` prefix from `go version` so it reads
  `go 1.27.5` like the other tool rows (was the redundant `go go1.27.5`)
- Docs: all seven presets documented (dracula and mono were missing),
  duplicate License badge removed, `xrandr` dropped from the requirements
  (the config only invokes `xdpyinfo`), percent-color thresholds described
  per the schema (green < 30%, yellow 30–70%, red > 70%), and the Colors
  row's OSC 10/11 behavior documented
- `$schema`, CI and the Makefile bumped to the **fastfetch 2.72.0** tag
  (release assets and schema file verified present); CI now also asserts
  the `Kernel` row renders

### Config v1.2.0
- **`Kernel` row** beside Chassis — running kernel release (`uname -r`)
- **`Load` row** in the Hardware section — 1/5/15-minute load averages, so
  the box's pressure is visible next to CPU and RAM (uptime and login rows
  stay in the Uptime section below)

### Config v1.1.0
- **`Processes` row** in the Hardware section (process + thread count) — the
  label keeps the fixed-width alignment, and the module works on plain Termux
  CLI, not just X11
- `$schema` pinned to the **2.71.0 release tag** instead of the moving `dev`
  branch, so schema drift cannot silently invalidate the config
- `disk.folders` defaults to `/data:/storage/emulated/0` (works on every
  device) instead of the author's SD-card UUID, with a comment explaining how
  to add your own mount point
- Desktop section documented as X11-only, and the two GPU rows
  (hardware model vs driver version) explained
- `ascii.txt` provenance/language added to the license note
- CI actually runs `fastfetch -c config.jsonc --pipe` on a real 2.71.0 binary
  and asserts the RAM/CPU/Disk rows render


## 🛠️ More from Mark44928

Tiny tools from the same family:

- [Pythonator](https://github.com/Mark44928/Pythonator) — Python rewrite of Plusalator — stdlib-only, `--eval`/`--json`
- [Solvamath](https://github.com/Mark44928/Solvamath) — terminal math puzzle game — seven puzzle types, daily seed, achievements
- [Bluney](https://github.com/Mark44928/Bluney) — blue-injected theme family — dark + light, single palette.json
- [Fluffless Prompt](https://github.com/Mark44928/FlufflessPrompt) — quiet Oh My Zsh theme — Git state, exit codes, clock
- [Weatui](https://github.com/Mark44928/Weatui) — friendly Open-Meteo weather TUI — saved cities, forecasts, no API key
- [Yellen](https://github.com/Mark44928/Yellen) — golden-yellow theme family — dark + light, single palette.json
- [Mark44928](https://github.com/Mark44928) — profile and project index
- [plusafetch](https://github.com/Mark44928/plusafetch) — C++23 fetch for Termux — ~23 ms, zero subprocesses on the default path
- [Plusalator](https://github.com/Mark44928/Plusalator) — C++17 calculator REPL — Qalculate-flavored, ghost autosuggest, 19 themes
- [GrubBlastersHTML](https://github.com/Mark44928/GrubBlastersHTML) — Turn-based artillery in one HTML file — 73 weapons, fully destructible terrain
- [SnakTUI](https://github.com/Mark44928/SnakTUI) — Snake game for the terminal — Textual + Python
- [Easy-Termux-Package-Manager](https://github.com/Mark44928/Easy-Termux-Package-Manager) — fzf-driven package manager for Termux — snapshots, audit, 194 tests
- [NoNameOS](https://github.com/Mark44928/NoNameOS) — OS simulation in a single C++17 file — virtual FS, real shell
- [Greenit](https://github.com/Mark44928/Greenit) — green-injected theme family — dark + light, single palette.json
- [CalculaHTML](https://github.com/Mark44928/CalculaHTML) — static HTML calculator — 16 themes + System mode, zero deps
- [debloat-android-tv](https://github.com/Mark44928/debloat-android-tv) — ADB debloat for rooted Android 9+ TV sticks & boxes
- [Android9-audios](https://github.com/Mark44928/Android9-audios) — 217 stock Android 9 system sounds + per-file SHA-256

## License

[MIT](LICENSE) — free to reuse, fork, or adapt. See [CONTRIBUTING.md](CONTRIBUTING.md)
to contribute; this project follows the standard [Code of Conduct](CODE_OF_CONDUCT.md).

---

<div align="center">
<img width="100%" src="https://api.star-history.com/svg?repos=Mark44928/android12-fastfetch&amp;type=Date" alt="Star history" />
</div>

---

**More projects:** [Mark44928's hub](https://mark44928.github.io/Mark44928/) — a family of mostly small tools for Termux, Linux, and the terminal; a few TUIs lean on Textual or FTXUI.
