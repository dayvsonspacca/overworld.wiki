A theme is how Overworld looks: the colours, type sizes, corner radii and spacing that the [[Shell]], the apps, [[Hyprland]], GTK apps and kitty all wear. Themes live in `config/overworld/themes`, one folder per theme.

## What a theme holds

Each theme is two files, `dark.json` and `light.json`, with the same shape:

- **`colors`**: hex colours by role, `#RRGGBB` or `#AARRGGBB` when they have transparency. The roles fall into surfaces (`background`, `raised`, `surface`, `divider`, `border`), text (`faint`, `subtle`, `textSoft`, `text`), accent (`accentDeep`, `accentPressed`, `accent`, `accentHover`, `accentText`, `accentLight`, `onAccent`, `selected`), states (`danger`, `added`), tints laid over other colours (`scrim`, `hoverTint`, `edge`, `activeTint`, `activeHoverTint`, `track`) and the sixteen terminal colours, `black` to `brightWhite`.
- **`font`**: `mono`, a list of font families to try in order, and `sizes`, from `footnote` to `largeTitle`.
- **`radii`**: from `small` to `pill`.
- **`space`**: spacing steps, keyed `1` to `8`.

Trimmed from `config/overworld/themes/amethyst/dark.json`:

```json
{
  "colors": {
    "background": "#1C1B21",
    "text": "#E4E2DC",
    "accent": "#8E62D1",
    "hoverTint": "#0FFFFFFF",
    "brightWhite": "#E4E2DC"
  },
  "font": {
    "mono": ["JetBrainsMono Nerd Font", "JetBrains Mono", "monospace"],
    "sizes": { "footnote": 11, "callout": 12, "body": 13, "content": 14, "title3": 15, "title2": 17, "title1": 22, "largeTitle": 26 }
  },
  "radii": { "small": 4, "control": 6, "panel": 8, "container": 10, "window": 14, "pill": 99 },
  "space": { "1": 4, "2": 8, "3": 12, "4": 16, "6": 24, "8": 32 }
}
```

Whether a theme is light or dark is not a flag: the apps and the shell decide from how bright `background` is.

## The four themes

| Theme | Accent, dark / light |
|---|---|
| `amethyst` | `#8E62D1` / `#7B52C4` |
| `cherry-grove` | `#D6A0A5` / `#B8687B` |
| `redstone` | `#D9241A` / `#C91F15` |
| `warden` | `#0FA3A8` / `#00858B` |

All eight files share the same fonts, radii and spacing, and the same 41 colour roles.

## theme.json

Nobody reads the theme folders to dress themselves. Everything reads one file, `~/.config/overworld/theme.json` (under `$XDG_CONFIG_HOME` when set), a symbolic link to the variant worn:

```
~/.config/overworld/themes      -> <repo>/config/overworld/themes
~/.config/overworld/theme.json  -> <repo>/config/overworld/themes/amethyst/dark.json
```

[[Seed]] makes both links (`src/Overworld.Seed/Program.cs`, `Steps/ThemeStep.cs`). With `--theme <name>` it links that theme; without it, the theme worn now stays, or `amethyst` on a new machine. The variant worn, dark or light, is kept either way, dark on a new machine.

Then each side reads `theme.json`:

- **The apps**: `ThemeSheet` in [[Web]] turns it into CSS variables every page reads (`--accent`, `--fs-body`, `--r-panel`, `--s-4`…), served as `/theme.css`. Without it, a page falls back to a plain dark scheme.
- **The shell**: `theme/Theme.qml` parses it and exposes the colours, some sizes and radii.
- **Hyprland**: `modules/theme.lua` reads the border colours from it when the config loads.

## Applying a theme

The [[Dye|Dye app]] applies themes, from its window or with:

```sh
overworld:dye themes apply --name warden --variant light
```

`ApplyThemeOp` swaps the `theme.json` link to the chosen variant in one move, writes the colours into GTK 4's `gtk.css` and kitty's `overworld.conf`, sets GNOME's preferred colour scheme, signals kitty to reload, and lights the `theme` signal on the [[Beacon]]. If `theme.json` is a real file rather than a link, it refuses, so nothing you wrote is overwritten.

On `theme`, everyone rereads the same file:

- every open app loads its `/theme.css` again, so colours, sizes, radii and spacing change at once, light or dark included (`WebHost`, see [[Web]]);
- the shell reloads `Theme.qml`'s file;
- the shell's `Borders` runs `hyprctl reload`, so Hyprland picks up the new border colours.

## Writing a new theme

The simplest way is Dye's `themes save`, which copies a theme and changes some colours:

```sh
overworld:dye themes save --name ocean --from amethyst --dark "accent=#3A7BD5" --light "accent=#2F62B0"
```

The name must be lowercase letters, digits and dashes, and not taken. The new theme keeps both variants, the fonts, radii, spacing and every colour you don't change; each change must name a role the source has. Dye writes the two files into `~/.config/overworld/themes/ocean`, which, through Seed's link, is `config/overworld/themes/ocean` in your clone, and lights `themes` so an open Dye lists it. Dye's window doesn't make themes itself; it shows this command, and the agent in its corner can save one for you (see [[Dye|Dye app]]).

You can also copy a theme's folder by hand and edit both files. Keep every role, size, radius and space step: the apps' pages lose the CSS variables a missing one would give, and the shell and Hyprland read particular roles by name. Every theme needs both `dark.json` and `light.json`: a folder missing one makes Dye's `themes list` fail with an error naming the file.
