Overworld is one .NET solution, `Overworld.slnx`, with a `Justfile` for the few commands you need. It installs on Arch Linux; building and testing work anywhere the .NET SDK does.

## Prerequisites

- The .NET SDK 10. `global.json` asks for `10.0.100` and rolls forward to later feature bands.
- [just](https://github.com/casey/just), to run the recipes.
- git.
- To run the desktop itself: Arch Linux, with `pacman`. [[Seed]] installs every package the session needs (Hyprland, Quickshell, kitty, zsh and the rest), so you don't have to.

On Arch, the first three are one command:

```sh
sudo pacman -S --needed dotnet-sdk just git
```

## Cloning

```sh
git clone https://github.com/dayvsonspacca/overworld.git ~/overworld
cd ~/overworld
```

Keep the clone where it is once installed: Seed links the config into it, so `~/.config/hypr` and the others point back at the repository.

On a fresh machine `scripts/install.sh` does all of this for you. It checks for `pacman`, installs `dotnet-sdk`, `just` and `git`, clones into `$OVERWORLD_REPO` (or `~/overworld`; if the clone is already there it pulls instead), and runs `just seed`.

## Build and test

```sh
just build    # dotnet build
just test     # dotnet test
```

`Directory.Build.props` holds the settings every project shares: `net10.0`, nullable on, and warnings treated as errors with the recommended analyzers, so a build with warnings fails. Every project whose name ends in `.Tests` becomes an xUnit v3 test project on its own; `global.json` runs them on Microsoft.Testing.Platform.

## Installing with Seed

```sh
just seed
```

This runs `dotnet run --project src/Overworld.Seed -- install`. Seed is itself an Overworld program: `install` is an operation like any other (see [[Bedrock]]), so `--help` lists its options, and `--theme <name>` picks the theme to wear.

Seed first looks for `Overworld.slnx` in the current folder and the folders above it, and stops if it can't find one. Then `InstallOp` runs a list of steps, in order, each one reporting what it did. The first step that fails stops the install, and the error says which steps were done before it. The plan, from `src/Overworld.Seed/Program.cs`:

1. **Packages.** Reads `src/Overworld.Seed/packages.json`, asks `pacman -T` which are missing, and installs those with `sudo pacman -S --needed`. AUR packages, if any, go through `yay` or `paru`.
2. **Config links.** Links `config/hypr`, `config/quickshell/overworld`, `config/kitty/kitty.conf`, `config/starship/starship.toml` and `config/overworld/themes` into `~/.config`, and `config/zsh/zshrc` to `~/.zshrc`. A link that already points at the right place is left alone; if a real file or folder is in the way, Seed stops and asks you to move it.
3. **Theme.** Links `~/.config/overworld/theme.json` to a theme file. Without `--theme`, the theme you wear now stays, or `amethyst` on a new machine; the variant, dark or light, is kept either way. See [[Themes]].
4. **The daemon.** Publishes `src/Overworld.Daemon` (Release, single file, framework-dependent) into `~/.local/share/overworld/bin` and links `~/.local/bin/overworld` to it. See [[Daemon]].
5. **The apps.** For Dye, Crafter, Allay and Painting in turn: publishes the app into `~/.local/share/overworld/apps/<app>`, writes its desktop entry with its icon into `~/.local/share/applications`, and links `~/.local/bin/overworld:<app>`.

Publishing goes into a `.new` folder first and only replaces the old one when `dotnet publish` succeeds. Set `OVERWORLD_BIN` or `OVERWORLD_APPS` to put the daemon or the apps somewhere else.

Running Seed again is safe: links already in place are kept and the programs are published afresh. When it is done, log out and pick Hyprland at the login screen; Hyprland's autostart runs `overworld`, which starts the daemon and the [[Shell]].

## The repository

- `src/`: the parts every app builds on, one project each: `Overworld.Bedrock`, `Overworld.Redstone`, `Overworld.Beacon`, `Overworld.Bell`, `Overworld.Chest`, `Overworld.Allay` and `Overworld.Allay.ClaudeCode`, `Overworld.Desktop`, the hosts `Overworld.Cli`, `Overworld.Mcp` and `Overworld.Hosting`, the `Overworld.Daemon` and `Overworld.Seed`.
- `apps/`: one folder per app, [[Crafter|Crafter app]], [[Allay|Allay app]] and [[Dye|Dye app]]. Each splits into its view models (`.Presentation`) and the Avalonia program (`.Desktop`), most with the app's own logic in `Overworld.Apps.<App>`, and tests beside them; plus the app's icon and `.desktop` template.
- `config/`: what Seed links into your home: [[Hyprland]] (Lua), the Quickshell [[Shell]], kitty, starship, zsh and the [[Themes]].
- `tests/`: test projects for the parts in `src/`, like `Overworld.Bedrock.Tests`.
- `scripts/install.sh`: the one-line installer.
