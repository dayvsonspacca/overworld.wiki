Seed installs Overworld on an Arch machine. It installs the packages Overworld needs, links its config and theme into your home, publishes the daemon and the apps, builds Glass, the window every app opens, and puts them on the `PATH`. Seed is an app with one operation, `install`. The code is in `src/Overworld.Seed`.

## Running it

From inside the repository:

```sh
just seed
```

That runs `dotnet run --project src/Overworld.Seed -- install` (`Justfile`). Seed looks for `Overworld.slnx` in the current folder or above it. If there is none, it stops with `seed.no_repository` (`Repository.cs`). The recipe takes no arguments, so to choose a theme, run Seed directly:

```sh
dotnet run --project src/Overworld.Seed -- install --theme amethyst
```

The `install` operation runs its steps in order (`InstallOp.cs`). Each step reports what it did, and the result is the list of those reports. Seed stops at the first step that fails. The error then also says which steps were done before it, so you can fix the problem and run Seed again. Every step is safe to repeat.

## Packages

The packages are listed in `src/Overworld.Seed/packages.json`, in two lists:

```json
{
  "repo": [
    "base-devel",
    "git",
    "dotnet-sdk",
    "rust",
    "nodejs",
    "npm",
    "just",
    "hyprland",
    …
    "quickshell",
    "webkit2gtk-4.1"
  ],
  "aur": []
}
```

`PackagesStep` asks `pacman -T` which of them are missing. Exit code 127 means some are, and pacman prints their names.

- Missing **repo** packages are installed with `sudo pacman -S --needed --noconfirm`.
- Missing **AUR** packages are installed with `yay` or `paru`, whichever is on the `PATH`. Seed doesn't call `makepkg` itself: a helper builds as the user and resolves conflicts with what is already installed, which bare makepkg does not. With no helper, Seed asks you to install one. The AUR list is empty today.

When nothing is missing, the step says "every package Overworld needs is installed".

Rust builds Glass, Node and npm build the apps' pages, and Glass draws them with WebKitGTK.

## Linking config

`LinkStep` makes a symbolic link from your home to the repository, so editing the repository changes the live config:

| In your home | From the repository |
|---|---|
| `~/.config/hypr` | `config/hypr` |
| `~/.config/quickshell/overworld` | `config/quickshell/overworld` |
| `~/.config/kitty/kitty.conf` | `config/kitty/kitty.conf` |
| `~/.config/starship.toml` | `config/starship/starship.toml` |
| `~/.zshrc` | `config/zsh/zshrc` |
| `~/.config/overworld/themes` | `config/overworld/themes` |

A link that already points to the right place is left alone. Seed never overwrites anything else. If the target is a file, a folder or a link to somewhere else, the step fails with `seed.taken` and asks you to move it away.

## The theme worn

`ThemeStep` links `~/.config/overworld/theme.json` to one theme variant, `config/overworld/themes/<name>/<variant>.json`. It keeps the one you wear unless you choose another:

- Without `--theme`, if `theme.json` already links to a theme that exists, it is kept as it is.
- With `--theme`, the named theme is linked, in the variant worn now (`dark` or `light`).
- On a new machine, `amethyst` is linked, in `dark`.

An unknown name fails with `seed.unknown_theme` and lists the themes there are. See [[Themes]] and the [[Dye|Dye app]], which changes the theme afterwards.

## Publishing the daemon and the apps

`PublishStep` runs `dotnet publish` in Release, as a single file that uses the installed .NET (`--self-contained false`), compiled ready to run so the apps open fast. It publishes into `<destination>.new` first and only replaces the old copy once the publish succeeds, so a failed build leaves the installed one working.

Compiling ready to run takes about a minute per program, and starts over every time however little changed. So Seed only publishes a program whose code changed (`Steps/Fingerprint.cs`): it hashes the paths and contents of every file that goes into it, its project and every project it references through `ProjectReference`, leaving out `bin/` and `obj/`, along with `Directory.Build.props`, `Directory.Build.rsp`, `Directory.Packages.props`, `global.json`, and the npm workspace's `package.json`, `package-lock.json` and `tsconfig.json`. The hash is kept as `.fingerprint` in the published folder; when it matches, the step says the program was kept unchanged. A change to an app republishes that app, a change to a project several share, like `Overworld.Web`, republishes each that uses it, and a run with nothing changed takes seconds. Delete a program's `.fingerprint` to have it published again.

- The [[Daemon]] goes to `~/.local/share/overworld/bin`, linked as `~/.local/bin/overworld`.
- Each app (Dye, Crafter, Allay, Painting) goes to `~/.local/share/overworld/apps/<app>`, linked as `~/.local/bin/overworld:<app>`, which is the app's command (`AppIdentity.Command`).

Two variables move them elsewhere:

- `OVERWORLD_BIN`: the folder for the daemon
- `OVERWORLD_APPS`: the folder for the apps

An app's page is built as part of its publish (see [[Web]]), so the published app carries it in `wwwroot`.

## Glass

`GlassStep` builds `src/Overworld.Glass` with `cargo build --release` and copies `overworld-glass` into `~/.local/share/overworld/glass`, where every app looks for it even without `~/.local/bin` on its `PATH`; a link step then puts it at `~/.local/bin/overworld-glass` too. Like the programs, it is built only when the crate changed: the step hashes every file in it but `target/` and keeps the hash beside the binary. A failed build stops Seed with `seed.glass_failed` and cargo's output.

## Launchers

`DesktopEntryStep` adds each app to the app launcher. It copies the app's icon (`icon.png`, or `<app>.svg`) next to the published app. It then fills in the app's `<app>.desktop` template from `apps/<App>/`, replacing `@APPS@` and `@ICON@`, and writes it to `~/.local/share/applications/<app>.desktop`.

## The PATH

Everything Seed links goes into `~/.local/bin`. Two places put that folder on the `PATH`: the linked `~/.zshrc` (`path=(~/.local/bin $path)`) and Hyprland's `config/hypr/modules/env.lua`, which adds it when it is missing. That way the session's autostart finds `overworld`, and so does your terminal.

## See also

- [[Building from source]]
- [[Hyprland]], [[Shell]], [[Themes]]
