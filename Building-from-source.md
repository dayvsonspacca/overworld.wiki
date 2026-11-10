Overworld is one .NET solution, `Overworld.slnx`, with the apps' pages as npm workspaces (`package.json`), Glass as a Rust crate (`src/Overworld.Glass`) and a `Justfile` for the few commands you need. It installs on Arch Linux; building and testing work anywhere the .NET SDK, Node and Rust do.

## Prerequisites

- The .NET SDK 10. `global.json` asks for `10.0.100` and rolls forward to later feature bands.
- Node and npm, which build the apps' pages. `dotnet build` runs them for you.
- Rust and cargo, which build Glass, the window every app opens. Tauri needs WebKitGTK and GTK 3 to build and run; on Arch that is `webkit2gtk-4.1`.
- [just](https://github.com/casey/just), to run the recipes.
- git.
- To run the desktop itself: Arch Linux, with `pacman`. [[Seed]] installs every package the session needs (Hyprland, Quickshell, Node, Rust, kitty, zsh and the rest), so you don't have to.

On Arch, enough to start is one command:

```sh
sudo pacman -S --needed dotnet-sdk just git
```

`just seed` installs the rest, Node, npm, Rust and WebKitGTK included, before it builds anything.

## Cloning

```sh
git clone https://github.com/dayvsonspacca/overworld.git ~/overworld
cd ~/overworld
```

Keep the clone where it is once installed: Seed links the config into it, so `~/.config/hypr` and the others point back at the repository.

On a fresh machine `scripts/install.sh` does all of this for you. It checks for `pacman`, installs `dotnet-sdk`, `just` and `git`, clones into `$OVERWORLD_REPO` (or `~/overworld`; if the clone is already there it pulls instead), and runs `just seed`.

## Build and test

```sh
just build    # dotnet build, then cargo build --release of Glass
just test     # dotnet test
```

`Directory.Build.props` holds the settings every project shares: `net10.0`, nullable on, and warnings treated as errors with the recommended analyzers, so a build with warnings fails. Every project whose name ends in `.Tests` becomes an xUnit v3 test project on its own; `global.json` runs them on Microsoft.Testing.Platform.

Each app's `.Desktop` project builds its page as part of `dotnet build` (`src/Overworld.Web/Page.targets`): the first build runs `npm ci` at the root, and after that a page is built again with Vite only when its sources, the kit's or the chat package's changed. `npm run check` checks the TypeScript of every page, the kit and the chat package at once (`tsconfig.json`). See [[Web]].

CI (`.github/workflows/ci.yml`) does the same on every push and pull request to `main`, in two jobs: one sets up .NET and Node 24 and runs `dotnet build` and `dotnet test`; the other installs WebKitGTK, GTK and libsoup and runs `cargo build` for Glass.

## Running an app from its sources

```sh
just dev crafter
```

runs an app from the repository against your real data, with its page served live by Vite, so saving a page redraws the window at once. It takes the app's name: `crafter`, `allay`, `dye` or `painting`. It needs Glass where apps look for it: installed by `just seed`, or set `OVERWORLD_GLASS` to one you built, like `src/Overworld.Glass/target/release/overworld-glass` after `just build`. See [[Web]].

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
5. **Glass.** Builds `src/Overworld.Glass` with `cargo build --release` into `~/.local/share/overworld/glass` and links `~/.local/bin/overworld-glass` to it.
6. **The apps.** For Dye, Crafter, Allay and Painting in turn: publishes the app, with its page, into `~/.local/share/overworld/apps/<app>`, writes its desktop entry with its icon into `~/.local/share/applications`, and links `~/.local/bin/overworld:<app>`.

Publishing goes into a `.new` folder first and only replaces the old one when `dotnet publish` succeeds. Set `OVERWORLD_BIN` or `OVERWORLD_APPS` to put the daemon or the apps somewhere else.

Running Seed again is safe: links already in place are kept, and only the programs whose code changed are built again. When it is done, log out and pick Hyprland at the login screen; Hyprland's autostart runs `overworld`, which starts the daemon, the [[Shell]] and Allay's service.

## The repository

- `src/`: the parts every app builds on, one project each: `Overworld.Bedrock`, `Overworld.Redstone`, `Overworld.Beacon`, `Overworld.Bell`, `Overworld.Chest`, `Overworld.Allay`, `Overworld.Allay.ClaudeCode` and `Overworld.Allay.Presentation`, `Overworld.Web` with the `Kit` and `Chat` packages, the Rust crate `Overworld.Glass`, the hosts `Overworld.Cli`, `Overworld.Mcp` and `Overworld.Hosting`, the `Overworld.Daemon` and `Overworld.Seed`.
- `apps/`: one folder per app, [[Crafter|Crafter app]], [[Allay|Allay app]], [[Dye|Dye app]] and [[Painting|Painting app]]. Each splits into its view models (`.Presentation`) and its program (`.Desktop`), whose `web/` folder holds its page, most with the app's own logic in `Overworld.Apps.<App>`, and tests beside them; plus the app's icon and `.desktop` template.
- `config/`: what Seed links into your home: [[Hyprland]] (Lua), the Quickshell [[Shell]], kitty, starship, zsh and the [[Themes]].
- `tests/`: test projects for the parts in `src/`, like `Overworld.Bedrock.Tests`.
- `package.json`, `package-lock.json` and `tsconfig.json`: the npm workspaces and the TypeScript settings every page shares.
- `scripts/install.sh`: the one-line installer.
