# android12-fastfetch

> **Discontinued.** This project is archived and no longer maintained.

[![CI](https://github.com/Mark44928/android12-fastfetch/actions/workflows/ci.yml/badge.svg)](https://github.com/Mark44928/android12-fastfetch/actions/workflows/ci.yml)
[![Pages](https://github.com/Mark44928/android12-fastfetch/actions/workflows/pages.yml/badge.svg)](https://github.com/Mark44928/android12-fastfetch/actions/workflows/pages.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Fastfetch](https://img.shields.io/badge/fastfetch-config-5e5ce6)
![Android 12](https://img.shields.io/badge/Android-12-3DDC84?logo=android&logoColor=white)
![Config version](https://img.shields.io/badge/config%20version-v1.3.0-blue)
![Termux](https://img.shields.io/badge/Termux-ready-000000?logo=termux)

A [Fastfetch](https://github.com/fastfetch-cli/fastfetch) config for **Android 12 / Termux** and the native **X11 Termux desktops** (XFCE, MATE, LXQt and friends). It prints a fixed-width table with sections for hardware, desktop, terminal, development and system, then the color palette.

<p align="center"><i>Real <code>fastfetch -c config.jsonc</code> output on the author's Android 12 Termux phone: the fixed-width bordered table (hardware, desktop, terminal, development, system) with the Gruvbox palette at the bottom. Captured with <a href="https://github.com/Mark44928/plusafetch/tree/main/scripts/ansi2png.py">plusafetch's <code>ptycapture + ansi2png</code></a>, which drives a pty and needs numpy + Pillow. This is live state and not a template, so RAM, battery and uptime differ between runs.</i></p>

<img src="docs/fastfetch.png" width="900" alt="Fastfetch running in Termux: fixed-width bordered hardware/desktop/terminal/development/system table with penguin ASCII logo, Gruvbox palette below"/>
<img src="docs/fastfetch-data.png" width="900" alt="android12-fastfetch with the full data layout and no logo"/>
<img src="docs/fastfetch-minimal.png" width="900" alt="android12-fastfetch minimal preset"/>

<!-- screenshots -->

## Screenshots

![fastfetch render](docs/screenshot-term.png)

## What's included

- `config.jsonc`: the Fastfetch config (JSONC, comments allowed)
- `ascii.txt`: the penguin ASCII logo referenced by the config

## Requirements

- [fastfetch](https://github.com/fastfetch-cli/fastfetch), **2.51.0 or newer** (that is where the JSONC config format landed); tested on 2.72.0
- A terminal with UTF-8, a Nerd Font, and truecolor for the icons and borders
- On Termux: `pkg install fastfetch`, or build from source
- Optional, for the Desktop section: `xdpyinfo`. Without it the X11 Backend row shows `Unknown` instead of failing

> **Before 2.51.0?** The JSONC config format was not stable yet. Upgrade with
> `pkg update && pkg upgrade fastfetch`, or take a release build from the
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
It records both files in `$XDG_STATE_HOME/android12-fastfetch/installed.tsv`,
and `bash install.sh --uninstall` removes them (or use `--keep-logo`).

### Manual

```bash
git clone https://github.com/Mark44928/android12-fastfetch.git
cd android12-fastfetch

mkdir -p ~/.config/fastfetch
cp config.jsonc ~/.config/fastfetch/config.jsonc
cp ascii.txt ~/ascii.txt

fastfetch
```

Fastfetch reads `~/.config/fastfetch/config.jsonc` by default. The config points the logo at `~/ascii.txt`, so either keep that path or edit `logo.source`.

### Companion presets

`presets/minimal.jsonc` keeps the logo and the Gruvbox key color, and trims the
dashboard to nine rows: OS, kernel, uptime, packages, shell, terminal, memory,
disk, date. Run it without replacing your main config:

```bash
fastfetch -c presets/minimal.jsonc --pipe
```

Six more presets ship alongside it, each with its own logo tint. `dracula`
(dark purple) and `mono` (grayscale) are variants of `minimal`; `greenit`,
`bluney`, `yellen` and `snaktui` recolor it with their palettes:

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

- **Logo.** Edit `logo.source` in `config.jsonc`, or set `"type": "builtin"` to use Fastfetch's built-in logos. `ascii.txt` is a penguin-style ASCII logo kept in `$HOME` (see its provenance note in [Notes](#notes-and-troubleshooting)).
- **Disk folders.** Edit `"folders"` to match your storage. The default is `/data:/storage/emulated/0`, the internal storage that works on every device. Run `ls /storage` to find an SD-card mount point such as `/storage/0143-1A2B` and add it, colon-separated. The Disk row also draws a colored usage bar (`{size-percentage-bar}` with `percent.type: 3`, green under 30%, yellow 30 to 70%, red above 70%). Change the `percent` thresholds, or drop the bar placeholder if you prefer plain `used / total (pct)`.
- **Percent colors.** RAM, SWAP, Disk and Battery percentages are colored by fastfetch itself against those thresholds; for Disk the colors land on the usage bar segments. They only show in an interactive terminal, because `--pipe` disables colors by design. Gate and CI output stays monochrome, though the disk bar's block glyphs still print.
- **Colors.** The config uses Gruvbox hex values. Change the `{##...}` colors to match your theme.
- **Sections.** Remove or comment out the modules you do not need (for example `battery`, `gpu`, `localip`, `wifi`, `camera` or `wm`). Detection modules that find nothing skip their row silently, as `wifi` does with Wi-Fi off and `camera` on a device without cameras, so the table stays aligned either way.
- **Key width.** The cursor constants (`\u001b[47D`, `\u001b[47C`, …) assume a 47-column value block. If you change the labels or the width, adjust those constants too.

## Notes and troubleshooting

- The config is **JSONC**: comments are allowed. Fastfetch accepts it, but strict JSON tools may not.
- **`--pipe` disables colors**, as `fastfetch -h` says outright. Key accents, percent colors and the logo tint only appear in an interactive terminal. Use `--pipe` output for structure checks, and a real terminal (or `script -qc 'fastfetch -c config.jsonc' /dev/null`) to see colors.
- `$schema` is pinned to the **2.72.0 release tag**. Bump it when you upgrade fastfetch so schema drift cannot quietly invalidate the config.
- In a plain Termux shell only the **X11 Backend** row of the Desktop section prints `Unknown`. Session, Display, Themes and Icons all detect Android correctly (WindowManager, the framebuffer, the GTK themes), and Wi-Fi, DNS and Local IP render everywhere. Delete the X11 Backend row if you never use Termux:X11; the command modules inside the config already gate themselves with `system` conditionals.
- The two GPU rows are intentional: **GPU** is the hardware model, **G-Driver** is the driver and version detail.
- The **Hardware** section (`RAM`, `CPU`, …) also renders correctly in plain Termux. Only the *X11 Backend* row needs Termux:X11.
- The Terminal section's **Colors** row asks the terminal for its fg/bg colors over OSC 10/11. The Termux app answers those queries, so the row appears in an interactive Termux session. Under `--pipe` or another headless run there is no terminal to answer and fastfetch skips the row; the config prints no dead placeholder either way.
- `xdpyinfo` comes from `x11-utils` on Debian/Ubuntu, or from the Termux X11 packages.
- Long values (CPU model, Terminal Font, theme strings) can push past the 47-column value block and shift the right border. Shorten the terminal font and theme values, or wrap them in a per-module `format` if your device shows misaligned rows.
- **`ascii.txt` provenance.** The penguin-style logo was assembled by the repo author from ASCII penguin art in the style of the classic `pingu`/`cowsay` lineage. It is a configuration asset covered by the repo's MIT license, not a stock fastfetch logo.
- The Disk row in the preview assumes the default `/data:/storage/emulated/0` mount points. Your own `disk` module prints differently once you add a custom `folders` entry.

## Changelog

### Config v1.3.0
- **New modules**, each checked to render on Android 12 / Termux:
  - `Device` (product name) and `Board` (SoC board name) in Hardware. They
    replace the `Chassis` row, which detects nothing on Android, where
    fastfetch skips the whole row silently.
  - `Wi-Fi` (SSID, band, signal) and `DNS` beside `Local IP`, which completes
    the network stack.
  - `Camera`, one row per camera (back and front on the author's phone).
  - `Init` (init system, pid 1), replacing the `Login` row, whose `users`
    module needs utmp and Android/Termux has no utmp.
- The old one-row **Uptime** section is now a **System** section holding
  Uptime and Init. The section border colors are unchanged.
- **Disk percent bar.** The Disk row draws a 10-cell colored usage bar
  (`{size-percentage-bar}` with `percent.type: 3`, thresholds 30/70). The old
  `- {filesystem}` suffix was dropped so the value stays at 42 of the 47
  available columns. RAM, SWAP and Battery percentages were already
  auto-colored by fastfetch.
- **Version row** uses the named `{project-name}`/`{version}` placeholders
  instead of the deprecated numeric ones.
- **Go row** strips the `go` prefix from `go version`, so it reads
  `go 1.27.5` like the other tool rows instead of the redundant
  `go go1.27.5`.
- Docs: all seven presets documented (dracula and mono were missing), the
  duplicate License badge removed, `xrandr` dropped from the requirements
  since the config only invokes `xdpyinfo`, percent-color thresholds described
  per the schema (green under 30%, yellow 30 to 70%, red above 70%), and the
  Colors row's OSC 10/11 behavior documented.
- `$schema`, CI and the Makefile bumped to the **fastfetch 2.72.0** tag, with
  the release assets and schema file verified present. CI also asserts that
  the `Kernel` row renders.

### Config v1.2.0
- **`Kernel` row** beside Chassis, showing the running kernel release
  (`uname -r`).
- **`Load` row** in the Hardware section for the 1/5/15-minute load averages,
  so the box's pressure is visible next to CPU and RAM. Uptime and login rows
  stay in the Uptime section below.

### Config v1.1.0
- **`Processes` row** in the Hardware section (process and thread count). The
  label keeps the fixed-width alignment, and the module works in a plain
  Termux CLI, not only under X11.
- `$schema` pinned to the **2.71.0 release tag** instead of the moving `dev`
  branch, so schema drift cannot quietly invalidate the config.
- `disk.folders` defaults to `/data:/storage/emulated/0`, which works on every
  device, instead of the author's SD-card UUID. A comment explains how to add
  your own mount point.
- The Desktop section is documented as X11-only, and the two GPU rows
  (hardware model vs driver version) are explained.
- `ascii.txt` provenance and language added to the license note.
- CI runs `fastfetch -c config.jsonc --pipe` on a real 2.71.0 binary and
  asserts the RAM/CPU/Disk rows render.


## 🛠️ More from Mark44928

Tiny tools from the same family:

- [Pythonator](https://github.com/Mark44928/Pythonator): Python rewrite of Plusalator, stdlib-only, with `--eval` and `--json`
- [Solvamath](https://github.com/Mark44928/Solvamath): terminal math puzzle game with seven puzzle types, a daily seed and achievements
- [Bluney](https://github.com/Mark44928/Bluney): blue-injected theme family, dark and light from one palette.json
- [Fluffless Prompt](https://github.com/Mark44928/FlufflessPrompt): quiet Oh My Zsh theme with Git state, exit codes and a clock
- [Weatui](https://github.com/Mark44928/Weatui): friendly Open-Meteo weather TUI with saved cities and forecasts, no API key needed
- [Yellen](https://github.com/Mark44928/Yellen): golden-yellow theme family, dark and light from one palette.json
- [Mark44928](https://github.com/Mark44928): profile and project index
- [plusafetch](https://github.com/Mark44928/plusafetch): C++23 fetch for Termux, about 23 ms and zero subprocesses on the default path
- [Plusalator](https://github.com/Mark44928/Plusalator): C++17 calculator REPL, Qalculate-flavored, with ghost autosuggest and 19 themes
- [GrubBlastersHTML](https://github.com/Mark44928/GrubBlastersHTML): turn-based artillery in one HTML file, 73 weapons and fully destructible terrain
- [SnakTUI](https://github.com/Mark44928/SnakTUI): Snake game for the terminal in Textual and Python
- [Easy-Termux-Package-Manager](https://github.com/Mark44928/Easy-Termux-Package-Manager): fzf-driven package manager for Termux with snapshots, audit and 194 tests
- [NoNameOS](https://github.com/Mark44928/NoNameOS): OS simulation in a single C++17 file, virtual FS and a real shell
- [Greenit](https://github.com/Mark44928/Greenit): green-injected theme family, dark and light from one palette.json
- [CalculaHTML](https://github.com/Mark44928/CalculaHTML): static HTML calculator with 16 themes, a System mode and zero deps
- [debloat-android-tv](https://github.com/Mark44928/debloat-android-tv): ADB debloat for rooted Android 9+ TV sticks and boxes
- [Android9-audios](https://github.com/Mark44928/Android9-audios): 217 stock Android 9 system sounds with a per-file SHA-256

## License

[MIT](LICENSE), free to reuse, fork or adapt. See [CONTRIBUTING.md](CONTRIBUTING.md)
if you want to contribute.

---

<div align="center">
<img width="100%" src="https://api.star-history.com/svg?repos=Mark44928/android12-fastfetch&amp;type=Date" alt="Star history" />
</div>

---

**More projects:** [Mark44928's hub](https://mark44928.github.io/Mark44928/), a family of mostly small tools for Termux, Linux and the terminal; a few of the TUIs lean on Textual or FTXUI.
