The daemon is `overworld`, the process that runs in the background for the whole session. It keeps the shell and Allay's service alive, answers the desktop's operations, shines the [[Beacon]] and keeps the [[Bell]]. The code is in `src/Overworld.Daemon`.

## Who starts it

[[Hyprland]] starts it when the session starts (`config/hypr/modules/autostart.lua`):

```lua
hl.on("hyprland.start", function()
    hl.exec_cmd("ibus-daemon -drx")
    hl.exec_cmd("overworld")
end)
```

`overworld` is found on the `PATH` because [[Seed]] links it into `~/.local/bin`, and `config/hypr/modules/env.lua` puts that folder first on Hyprland's `PATH`.

## One command, two roles

`Program.cs` hands everything to `AppHost.RunAsync` (`src/Overworld.Hosting/AppHost.cs`):

- **`overworld`**, with no arguments, runs the daemon.
- **`overworld <operation> [options]`** runs one operation from the command line, like `overworld pins list --place taskbar`. The words of the operation's name are spoken with spaces.
- **`overworld mcp`** serves the same operations as MCP tools over stdin and stdout, one tool per operation, named after it (`src/Overworld.Mcp/McpHost.cs`).

In the last two roles the operations are wrapped in `RemoteOperation`. They don't run in that process; they are sent over [[Redstone]] to the daemon that is already running. See [[How an operation travels]].

## What the daemon does

`RunDaemonAsync` builds the parts and `OverworldDaemon` runs them:

1. Finds the shell (`Shell/ShellLocator.cs`): `$OVERWORLD_SHELL`, or `~/.config/quickshell/overworld`, which must hold `shell.qml`.
2. Starts the Redstone server on `overworld.sock`. If another daemon already answers there, it stops with exit code 3.
3. Starts the beacon on `overworld-beacon.sock`.
4. Starts Allay's service and keeps it running.
5. Runs the Spawner until the shell exits or the daemon is asked to stop.

SIGTERM and SIGINT stop it cleanly (`Lifetime/ShutdownSignal.cs`). The shell is stopped, Allay is asked to finish, the servers are cancelled and the socket files are removed.

## The Spawner

`QuickshellSupervisor` (`Spawner/QuickshellSupervisor.cs`) keeps the [[Shell]] running. It starts `qs -p <shell>` and waits for it:

- If Quickshell exits with 0, the daemon is done too.
- If it crashes, it is started again. `RestartPolicy` allows three restarts within 30 seconds. One crash more and the daemon gives up with exit code 2 ("Quickshell crashed too many times").
- When the daemon stops, Quickshell gets two seconds to end before it is killed.
- Before each start, unless `QS_ICON_THEME` is already set, it asks `gsettings get org.gnome.desktop.interface icon-theme` and passes the answer as `QS_ICON_THEME`, so the shell draws the same icons as the apps.

## Allay

`AllaySupervisor` (`Spawner/AllaySupervisor.cs`) keeps [[Allay]]'s service running, where every app's chats live. It starts `overworld:allay serve`, found on the `PATH`, and waits for it:

- If Allay stops, it is started again, under the same kind of `RestartPolicy` as Quickshell: three restarts within 30 seconds. One more and the supervisor gives up until the daemon restarts; the shell and the daemon go on.
- If Allay exits with 3, another service already answers on its socket, so the supervisor checks again 30 seconds later instead of counting a crash.
- If `overworld:allay` isn't installed, it says so and stops trying: agents then run inside the apps, as they did before the service.
- When the daemon stops, Allay gets five seconds to save its chats and end before it is killed.

## Operations it answers

```csharp
Operation.From(new PingOp()),
Operation.From(new LightBeaconOp(beam)),
Operation.From(new ListPinsOp(places)),
Operation.From(new AddPinOp(places, beam)),
Operation.From(new RemovePinOp(places, beam)),
Operation.From(new RingBellOp(board, beam, TimeProvider.System)),
Operation.From(new ListNoticesOp(board)),
// bell-answer, bell-open, bell-withdraw, bell-collect
```

`beacon-light` is described on [[Beacon]], and the `bell-*` operations on [[Bell]]. Every operation shares one `Beam`, so a pin or a notice can light its signal straight away.

## Pins

Pins are the apps pinned to the start menu and to the taskbar, in order, by desktop entry id (like `firefox`). They live in `Pins/`:

| Operation | Input | Result |
|---|---|---|
| `pins-list` | `place` | that place's pins |
| `pins-add` | `place`, `app` | adds the app at the end if it isn't there, and lists the pins |
| `pins-remove` | `place`, `app` | removes it, and lists the pins |

`place` is `menu` or `taskbar`. Any other place fails with `pins.unknown_place`, and an empty app fails with `pins.app_empty`. Each place is a `PinStore` over a [[Chest]] file: `~/.local/share/overworld/pins/menu.json` and `taskbar.json`, each a list of ids. Adding or removing a pin lights `pins`.

The shell's `apps/PinList.qml` (one for `menu`, one for `taskbar`, in `apps/Pins.qml`) calls `pins-list` when it connects to the daemon and again whenever `pins` is lit. It pins and unpins with `pins-add` and `pins-remove`. From a terminal:

```sh
overworld pins add --place taskbar --app firefox
```

## Logs

The daemon logs to the console through its own formatter (`Logging/`): the shell starting, the icon theme used, crashes and restarts, "Shining on …" for the beacon, and Allay starting, stopping and restarting.
