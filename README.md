# Solstice — Duskwatch

A dark companion to Reef. Duskwatch pairs slate from [CDE Default](https://github.com/cdesktopenv/cde/blob/master/cde/programs/palettes/Default.dp) with a lighter orchid version of [NorthernSky’s mauve](https://github.com/cdesktopenv/cde/blob/master/cde/programs/palettes/NorthernSky.dp). Bright teal distinguishes links from ordinary text.

![Solstice Duskwatch with Neovim, btop, a terminal and Folio on the slate and muted orchid Solyaris wallpaper](preview.png)

## Install

```bash
omarchy theme install https://github.com/circumspace/omarchy-solstice-duskwatch-theme
```

Select **Solstice Duskwatch** in the theme picker. For a manual install, clone the repository instead:

```bash
git clone https://github.com/circumspace/omarchy-solstice-duskwatch-theme ~/.config/omarchy/themes/solstice-duskwatch
omarchy theme set solstice-duskwatch
```

## Palette

| Role | Color |
| --- | --- |
| Canvas | `#2A3842` |
| Body text | `#E8EDEF` |
| Focused window and terminal selection | `#D29DBD` |
| Selected terminal text | `#1A242C` |
| Inactive window | `#46586A` |
| Prompts and btop selected text | `#E4B1D0` |
| btop selected row | `#514657` |

Omarchy generates the terminal, editor and shell palettes from [`colors.toml`](colors.toml). The six standard terminal hues and their six bright variants use lighter ink for emphasis. The lowest contrast among these twelve colors is 4.81:1 on the canvas. Selected text in btop has 4.86:1 contrast against its row.

## Wallpapers and bar

The preview shows **Solyaris** with the transparent top bar and four equally sized, undimmed windows. The theme leaves your bar layout, fonts, window corners and opacity settings alone.

The [eleven 6K wallpapers](backgrounds/) use [NsCDE](https://github.com/NsCDE/NsCDE) tile patterns at 8× scale. All eleven wallpapers use the same two-color pair: slate `#22303A` and muted orchid `#65425C`. Their colors keep the clock, logo and workspace indicators visible through a clear bar. Cycle wallpapers with `omarchy theme bg next`. For a busy personal photo, try `omarchy bar background glassy` or `omarchy bar background opaque`. Use `omarchy bar background none` to return to a clear bar.

Captured with [Omarchy Theme Photograph](https://github.com/andreas-bylund/omarchy-theme-photograph).

## Wallpaper showcase

Each wallpaper is the theme’s own two-color NsCDE pattern. Click a thumbnail for the full 6K image.

<table>
<tr><td><a href="backgrounds/1-Solyaris.png"><img src="backgrounds/1-Solyaris.png" width="300" alt="Solyaris"></a></td><td><a href="backgrounds/2-Dune.png"><img src="backgrounds/2-Dune.png" width="300" alt="Dune"></a></td><td><a href="backgrounds/3-Toronto.png"><img src="backgrounds/3-Toronto.png" width="300" alt="Toronto"></a></td><td><a href="backgrounds/4-SandLight.png"><img src="backgrounds/4-SandLight.png" width="300" alt="SandLight"></a></td></tr>
<tr><td><a href="backgrounds/5-CircuitBoards.png"><img src="backgrounds/5-CircuitBoards.png" width="300" alt="CircuitBoards"></a></td><td><a href="backgrounds/6-Lattice.png"><img src="backgrounds/6-Lattice.png" width="300" alt="Lattice"></a></td><td><a href="backgrounds/7-PinStripe.png"><img src="backgrounds/7-PinStripe.png" width="300" alt="PinStripe"></a></td><td><a href="backgrounds/8-RicePaper.png"><img src="backgrounds/8-RicePaper.png" width="300" alt="RicePaper"></a></td></tr>
<tr><td><a href="backgrounds/9-RakedSand.png"><img src="backgrounds/9-RakedSand.png" width="300" alt="RakedSand"></a></td><td><a href="backgrounds/10-Wooly.png"><img src="backgrounds/10-Wooly.png" width="300" alt="Wooly"></a></td><td><a href="backgrounds/11-Ankh.png"><img src="backgrounds/11-Ankh.png" width="300" alt="Ankh"></a></td></tr>
</table>

## Other Solstice themes

[Crimson](https://github.com/circumspace/omarchy-solstice-crimson-theme) · [Tundra](https://github.com/circumspace/omarchy-solstice-tundra-theme) · [Nightwatch](https://github.com/circumspace/omarchy-solstice-nightwatch-theme) · [Reef](https://github.com/circumspace/omarchy-solstice-reef-theme)

## License

MIT — see [LICENSE](LICENSE).
