# Solstice — Duskwatch

The **dark** companion to [Solstice Reef](https://github.com/circumspace/omarchy-solstice-reef-theme):
the authentic CDE "Default" palette (`Default.dp`) with its canvas inverted to
dark slate and NorthernSky's mauve selection — reef water at dusk. Mauve
titlebars and selection, teal-slate chrome, and dark slate windows, named for
the hour the CDE workstation's mauve glows against a darkening sky.

Every core color is slot-exact from `Default.dp` (canvas excepted — CDE's
default backdrop was light-slate) plus `NorthernSky.dp`'s mauve slot, so the
mauve reads at 3.6:1 and the teal at 3.4:1 on the canvas. See
[Solstice Reef](https://github.com/circumspace/omarchy-solstice-reef-theme)
for the lpight variant.
:q\
## Preview

![Solstice Duskwatch](screenshots/duskwatch.png)

Captured with [omarchy-theme-photograph](https://github.com/andreas-bylund/omarchy-theme-photograph)
(its `hero` scene: editor, system monitor, terminal, and Files on `backgrounds/`
tiled 2×2, square corners, virtual screen at 1920×1080 @2×):

```bash
OTP_FILES_DIR=<theme>/backgrounds omarchy-theme-photograph shoot --scenes hero --keep-png --out <dir>
```

## Install

```bash
omarchy theme install https://github.com/circumspace/omarchy-solstice-duskwatch-theme
```

Then select **Solstice Duskwatch** from the Omarchy theme picker.

Or manually:

```bash
git clone https://github.com/circumspace/omarchy-solstice-duskwatch-theme \
  ~/.config/omarchy/themes/solstice-duskwatch
```

## Palette

| Role | Hex | Source |
|------|-----|--------|
| Mauve (selection, active border) | `#A47591` | `NorthernSky.dp` slot 1, exact |
| Teal (chrome, menubars) | `#4992A7` | `Default.dp` slot 6, exact |
| Slate (workspace buttons) | `#8998AA` | `Default.dp` slot 3, exact |
| Dark slate (troughs, recessed) | `#686F82` | `Default.dp` slot 4, exact |
| Canvas (terminal, docs) | `#22303A` | inverted CDE default backdrop |
| Ink (foreground) | `#E8EDEF` | ink on dark slate |

Full provenance in [`palette.txt`](palette.txt).

## What's themed

- **Hyprland** — mauve active border (`#A47591`) over a dark slate inactive
  border (`#46586A`) — warm vs subdued cool, so focus is always obvious.
- **GTK 3 / GTK 4** — teal-slate chrome over dark slate window bodies, mauve
  selection; sharp CDE corners (`border-radius: 0`). GTK loads user CSS once
  at startup, so **restart** GTK apps after switching *into or out of* this
  theme for colors to take.
- **Terminal** — Ghostty / Alacritty / Kitty / foot palettes generated from
  `colors.toml`; terminals sit on the dark slate canvas with every ANSI color
  at 3.8:1 or better.
- **Browser chrome** — `chromium.theme` sets the frame tint; apply with
  `omarchy theme set browser` (the policy write needs sudo). For full
  toolbar/tab colors, enable **Use GTK** in the browser's appearance settings —
  Chromium picks up this theme's GTK CSS.
- **Neovim** — generated from `colors.toml` by Omarchy 4's theme pipeline.
- **btop, Zed/VS Code, Helix** — generated from `colors.toml`.

## Wallpapers

Eleven procedurally-generated backdrops in `backgrounds/` (6K), rendered at
an 8× tile scale from [NsCDE](https://github.com/NsCDE/NsCDE) XPM patterns
with the Motif colorset derived from this palette's canvas (`bg #22303A`,
`ts #91989D`, `bs #646E75`, `sel #434F57`): **Solyaris, Dune, Toronto,
SandLight, CircuitBoards, Lattice, PinStripe, RicePaper, RakedSand, Wooly,
Ankh**. Regenerate them with
[circumspace/scripts `gen-cde-wallpapers`](https://github.com/circumspace/scripts).

## Solstice family

- [Solstice Reef](https://github.com/circumspace/omarchy-solstice-reef-theme)
  — the light variant this theme inverts
- [Solstice Daylight](https://github.com/circumspace/omarchy-solstice-daylight-theme)
  — Solaris 9 CDE capture
- [Solstice Nightwatch](https://github.com/circumspace/omarchy-solstice-nightwatch-theme)
  — NsCDE dark companion
- [Solstice Crimson](https://github.com/circumspace/omarchy-solstice-crimson-theme)
  — original Solaris CDE Crimson4 palette

## Credits

- CDE "Default" palette: [cdesktopenv/cde](https://github.com/cdesktopenv/cde)
- [NsCDE](https://github.com/NsCDE/NsCDE) backdrop tiles

## License

MIT — see [LICENSE](LICENSE).
