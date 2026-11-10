Dye is Overworld's app for colour: palettes as a gallery of cards, the desktop's [[Themes]] previewed and applied, and the profile picture the shell shows. Its code lives in `apps/Dye`; it runs as `overworld:dye`.

![Dye showing the warden theme](https://raw.githubusercontent.com/dayvsonspacca/overworld/main/.github/assets/screenshots/dye.png)

The window has three pages, picked by chips in the title bar or by Ctrl+1, Ctrl+2 and Ctrl+3, which are also in the command palette (`web/src/main.tsx`, see [[Web]]). An agent waits in its corner to make themes and palettes with you (see below).

## Palettes

A palette is a name and a list of colours (`Palettes/Palette.cs`). Dye keeps them in `~/.local/share/overworld/dye/palettes.json` (see [[Chest]]), in the order they were saved; a name can be used only once.

The page is a gallery: a card for each palette, a strip of its colours with its name and how many there are, and a last card to make a new one, which shows the colours as chips while they are typed. None is open at first. Opening a card spreads its colours as tall bands, each with its hex and RGB, in black or white ink depending on whether the colour is light; a click copies a colour, **Copy all** copies every hex, and Esc, or **All palettes**, puts it back (`PalettesViewModel.cs`, `NewPaletteViewModel.cs`).

## Themes

The Themes page lists every theme in `~/.config/overworld/themes`, marking the one worn now and its variant. For the selected theme it shows:

- a preview of an app and the shell in its colours: a small Crafter window and a "Theme applied" toast, drawn from the theme's `background`, `raised`, `surface`, `divider`, `text`, `accent` and a few more roles (`ThemeLook.cs`);
- every colour by role, grouped as Surfaces, Text, Accent, States, Tints and Terminal, with any other role under Other (`RoleGroup.cs`). Colours with transparency are marked as tints;
- a dark / light switch, and an Apply button.

Apply calls the `themes-apply` operation with the selected theme and the variant shown. The button reads "Applied" when that is already what is worn.

The page cannot make a theme. It says that new themes come from a terminal or an agent, and shows the command to copy, filled in with the selected theme:

```sh
overworld:dye themes save --name ocean --from amethyst --dark "accent=#3A7BD5" --light "accent=#2F62B0"
```

## Profile

The Profile page shows the account's name and picture (`~/.face`), lets you set or remove it, and previews the start menu with it.

## Operations

Every operation is reached from the command line, from agents over MCP and from the window (see [[How an operation travels]]). Words of the name become words of the command; options are the input's properties in kebab case.

| Command | What it does |
|---|---|
| `overworld:dye themes list` | Every theme with its colours, and which is worn now. |
| `overworld:dye themes show --name <n>` | One theme, and whether it is worn. |
| `overworld:dye themes save --name <n> --from <theme> [--dark role=hex …] [--light role=hex …]` | A new theme copied from another, with some colours changed. |
| `overworld:dye themes apply [--name <n>] [--variant dark\|light]` | Wear a theme. |
| `overworld:dye list` | Every palette. |
| `overworld:dye show --name <n>` | One palette, by its exact name. |
| `overworld:dye save --name <n> --colors <hex,…>` | A new palette. |
| `overworld:dye profile show` | The account's name and picture. |
| `overworld:dye profile picture set --file <path>` / `remove` | Copy in a new picture, or remove it, and signal `profile`. |

**Save** (`SaveThemeOp.cs`) needs a free name of lowercase letters, digits and dashes, and a theme to start from. The new theme keeps both variants, the fonts, radii and spacing, and every colour not changed. Each change is `role=#RRGGBB` or `#AARRGGBB`, for a role the source already has; a role changed twice, an unknown role or a bad hex is an error. It writes `dark.json` and `light.json` into a new folder and lights the `themes` signal.

**Apply** (`ApplyThemeOp.cs`) leaves out the name to keep the theme worn now, and the variant to keep the one worn now, or dark if none is. Then it:

1. points `~/.config/overworld/theme.json` at the theme's variant file, swapping the link in one move (`ThemeStore.ApplyAsync`); if `theme.json` is a real file rather than a link, it refuses;
2. writes the colours into `~/.config/gtk-4.0/gtk.css` and sets GNOME's `color-scheme` to `prefer-dark` or `prefer-light` with `gsettings`;
3. writes `~/.config/kitty/overworld.conf` and sends `USR1` to running kitty windows so they reload;
4. lights the `theme` signal on the [[Beacon]].

If GTK or kitty fails, the theme is still applied and the error says which part was missed. The shell, Hyprland's borders and every open app answer the signal (see [[Shell]], [[Web]]). The open Dye window reloads its themes on `theme` or `themes`, and its profile on `profile`.

## The agent in the corner

Dye has a chat in a bubble: the Allay in the window's corner, in the agent's colour, sparkling while it works. A click or Ctrl+J opens the chat over the window, and Esc closes it. An empty chat offers a few starts, like "Make a light variant of the theme I wear".

It is a disposable chat (`ChatViewModel` from `Overworld.Allay.Presentation`, opened by a `Lobby`, see [[How a chat works]]): Allay's service holds it while Dye is open, and it ends when Dye closes, so nothing is kept. `Agents/DyeBrief.cs` briefs it with what Dye is, how a theme is shaped and to show what it made before applying anything, and hands it Dye's own operations by command, `overworld:dye mcp`. Reads are free: `list`, `show`, `themes-list`, `themes-show` and `profile-show`; anything that writes, like `themes-save` or `themes-apply`, asks first. What the agent shows, a palette or a theme, appears in an item frame in the chat. A permission or a question rings the [[Bell]] from `dye`, quietly while the chat is open in the active window, so a toast only comes when you are away; **Open** brings the window and the chat back.

## Lent to other apps

Dye lends its palettes and themes, so an app can show one inside itself, like a palette in a [[Crafter|Crafter app]] chat (see [[How an app opens inside another]]). `DyeLender` (`Overworld.Apps.Dye.Presentation/Lending`) reads what an operation gave back with Dye's own records:

- `{ name, colors }` is a palette, lent as a `PaletteLoan` keyed `dye:palette:<name>` and titled like `Sea · 5 colors`, with the same swatches as the Palettes page;
- `{ name, dark, light }` is a theme, lent as a `ThemeLoan` keyed `dye:theme:<name>`, with its colours grouped by role as on the Themes page, in the variant worn, or dark when it isn't worn; its title says which, like `amethyst · dark · worn`.

A palette with no colours, or one that doesn't read, lends nothing. The host's page draws the loans with `@overworld/chat`'s `LoanView`: a palette as a band per colour with its hex at the foot, a theme as each role's sample, name and hex, grouped.

## The code

`apps/Dye` splits like the other apps:

- `Overworld.Apps.Dye`: the operations and their stores, in `Palettes/`, `Themes/`, `Profiles/` and `Colors/`, built on [[Bedrock]], [[Beacon]] and [[Chest]], and the agent's brief in `Agents/`. `GtkSheet`, `KittyConf`, `GsettingsColorScheme` and `SignaledKitty` are what Apply touches outside Overworld.
- `Overworld.Apps.Dye.Presentation`: the view models (`DyeViewModel`, `PalettesViewModel`, `ThemesViewModel`, `ProfileViewModel`), which only call operations, and the lender.
- `Overworld.Apps.Dye.Desktop`: the page in `web/` and `Program.cs`, which builds the operations and hands them to `AppHost`. With no arguments it opens the window, with its chat; `mcp` serves the operations to agents; otherwise it runs the operation named.
- `Overworld.Apps.Dye.Tests` and `Overworld.Apps.Dye.Presentation.Tests`.
