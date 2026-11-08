Overworld's session runs on [Hyprland](https://hyprland.org). Its config lives in `config/hypr`, which [[Seed]] links to `~/.config/hypr`. It is written in Lua, against Hyprland's `hl.*` API: there is no `hyprland.conf` and no hyprlang anywhere.

## hyprland.lua

The entry point only loads the modules, in order, then a local file if there is one:

```lua
require("modules.monitors")
require("modules.env")
-- input, general, animations, binds, switcher, rules
require("modules.permissions")
require("modules.autostart")

local config = os.getenv("XDG_CONFIG_HOME") or (os.getenv("HOME") .. "/.config")
local overrides = loadfile(config .. "/hypr/hyprland.local.lua")
if overrides then
    overrides()
end
```

`~/.config/hypr/hyprland.local.lua` is not in the repository. It is the place for what belongs to one machine: a monitor's mode, another keyboard layout, a different terminal. Because it runs last, anything it sets wins.

## Modules

Each file in `config/hypr/modules` does one thing:

- **`monitors.lua`**: one rule for every output: preferred mode, automatic position and scale. Nothing names a particular screen.
- **`env.lua`**: cursor size, `GTK_IM_MODULE=ibus`, and `~/.local/bin` on the `PATH`, where Seed links `overworld` and the apps.
- **`input.lua`**: keyboard layout (`br`, `abnt2` by default), numlock on, focus follows the mouse, natural scrolling on touchpads, and a three-finger horizontal swipe between workspaces.
- **`general.lua`**: gaps, a 2 px border, the dwindle layout, rounding, shadow and blur. The border colours come from the theme: a gradient from `accentLight` to `accent` on the active window, `border` on the others.
- **`theme.lua`**: reads `~/.config/overworld/theme.json` and returns `theme.color(role)`, which turns a `#RRGGBB` or `#AARRGGBB` hex into Hyprland's `rgba(...)`. It reads the file once, when the config loads; the [[Shell]] runs `hyprctl reload` when the [[Beacon]] signals a new theme. See [[Themes]].
- **`animations.lua`**: curves and animations for windows, layers, fades and workspaces. Layers fade in over about 100 ms, so the menu and the control center feel immediate.
- **`binds.lua`**: the keys (below).
- **`switcher.lua`**: Alt+Tab, written in Lua. Holding Alt, Tab and Shift+Tab step through the windows in the order they were last focused; letting go of Alt ends the switch (a timer polls the key with `hl.is_key_down`), and Alt+Escape goes back to where you started.
- **`rules.lua`**: window rules (no app may maximise itself, a fix for XWayland drags, picture-in-picture floats pinned in the corner) and blur behind the shell's `overworld:taskbar`, `overworld:menu` and `overworld:control` layers.
- **`programs.lua`**: the terminal (`kitty`), file manager (`nautilus`) and calculator (`gnome-calculator`) the binds open.
- **`permissions.lua`**: see below.
- **`autostart.lua`**: on `hyprland.start`, runs `ibus-daemon -drx` and `overworld`, the [[Daemon]], which starts the shell.

## Binds that reach the shell

The shell answers IPC calls (see [[Shell]]), and `binds.lua` reaches it with `qs -p <shell> ipc call`. The shell's folder is `$OVERWORLD_SHELL`, or `~/.config/quickshell/overworld`, the same one the daemon uses. The start menu is the exception: `hl.dsp.global` hands Super straight to the shell's `overworld:menu` global shortcut, since starting `qs` on every press made the menu slow to open.

```lua
local shell = os.getenv("OVERWORLD_SHELL") or (config .. "/quickshell/overworld")
local ipc = "qs -p " .. shell .. " ipc call "

hl.bind(mod .. " + Super_L", hl.dsp.global("overworld:menu"), { release = true })
hl.bind(mod .. " + A",       hl.dsp.exec_cmd(ipc .. "control toggle"))
hl.bind(mod .. " + L",       hl.dsp.exec_cmd(ipc .. "lock lock"))
```

| Keys | Shell call |
|---|---|
| Super, pressed and released alone | the `overworld:menu` global shortcut |
| Super+A | `control toggle` |
| Super+L, or the screensaver key | `lock lock` |
| Print, or Super+Shift+S | `capture open` |
| Shift+Print | `capture screen` |

## Other binds

| Keys | Does |
|---|---|
| Super+T / Super+E | Terminal / file manager |
| Super+W | Close the window |
| Super+F | Float or tile the window |
| Super+arrows / Super+Shift+arrows | Move the focus / move the window |
| Super+1…0 / Super+Shift+1…0 | Go to workspace 1–10 / send the window there |
| Super+scroll | Previous or next workspace |
| Super+left drag / right drag | Move / resize a window |

The media, volume and brightness keys call `playerctl`, `wpctl` and `brightnessctl`, and work on the lock screen too. Volume and brightness repeat when held.

## Permissions

`permissions.lua` turns on Hyprland's permission system and allows only Quickshell to capture the screen, which the shell needs for window previews, the lock screen and screenshots:

```lua
hl.config({ ecosystem = { enforce_permissions = true } })

hl.permission(".*/quickshell", "screencopy", "allow")
```

## Nothing tied to one machine

The config in the repository is the same on every machine. Paths come from `$HOME` and `$XDG_CONFIG_HOME`, monitors are matched by a catch-all rule, and colours come from whatever theme is worn. The few defaults that are a matter of taste, like the keyboard layout or the programs, go in `hyprland.local.lua` when they don't fit.
