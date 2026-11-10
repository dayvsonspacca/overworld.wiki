The beacon tells whoever cares that something changed. It says only *what* changed, by name, like `pins` or `theme`. Whoever watches then reads the new state again on its own. The shell and the apps stay current this way without polling. The code is in `src/Overworld.Beacon`.

## The socket

The [[Daemon]] shines the beacon on a Unix socket next to its [[Redstone]] socket:

- `$XDG_RUNTIME_DIR/overworld.sock`: operations (Redstone)
- `$XDG_RUNTIME_DIR/overworld-beacon.sock`: signals (Beacon)

If `XDG_RUNTIME_DIR` is not a full path, both go in the temp folder instead (`SocketPath.Resolve` in `src/Overworld.Redstone/SocketPath.cs`).

A watcher connects and reads. Each signal arrives as one line of JSON:

```json
{"signal":"pins"}
```

The beacon only sends. Nothing a watcher writes is read. The beacon also keeps no history, so a watcher sees only the signals lit while it is connected.

## Inside the daemon

`BeaconServer` (`BeaconServer.cs`) binds the socket, removing a stale file first, and accepts watchers. Each watcher gets its own feed from the `Beam`. `Beam` (`Beam.cs`) fans each signal out to every watcher through a bounded channel of 16. A watcher that falls behind loses its oldest signals, not the newest, and never slows the others down. When the daemon stops, the socket file is deleted.

## Lighting a signal

A signal is lit with the operation `beacon-light` (`LightBeaconOp.cs`), which the daemon answers. Its one input is the signal's name. The name is trimmed, and an empty one fails with `beacon.signal_empty`. From the command line:

```sh
overworld beacon light --signal theme
```

The apps light signals through `BeaconClient`, which sends the same operation over Redstone:

```csharp
var request = new Request(LightBeaconOp.Name, new JsonObject { ["signal"] = signal });
var response = await client.SendAsync(request, cancellationToken);
```

The daemon's own operations, the pins and the [[Bell]], don't go through Redstone. They hold the `Beam` and call `beam.Light(...)` directly.

## Watching

- **In C#**, `BeaconWatcher` (`BeaconWatcher.cs`) is an `IAsyncEnumerable<string>` of signal names. If the daemon is not there, or goes away, it tries again every two seconds and keeps going, so an app can start before the daemon. Lines it can't read are skipped.
- **In the shell**, the singleton `config/quickshell/overworld/daemon/Beacon.qml` reads the same socket and emits `lit(name)`. Components react with a `Connections { target: Beacon }` block.

```csharp
await foreach (var signal in beacon.WatchAsync(CancellationToken.None))
{
    if (signal == "theme")
    {
        page.Emit("theme");
    }

    page.Emit("signal", signal);
}
```

That loop is from `src/Overworld.Web/WebHost.cs`, so every app window takes on a new theme when it is lit, and its page hears every other signal too (see [[Web]]).

## The signals so far

| Signal | Lit by | Watched by |
|---|---|---|
| `pins` | the daemon, on `pins-add` and `pins-remove` (`src/Overworld.Daemon/Pins`) | the shell's `PinList.qml`, which lists the pins again |
| `theme` | the [[Dye\|Dye app]], on `ApplyThemeOp` | the shell's `Theme.qml` (rereads the theme) and `Borders.qml` (runs `hyprctl reload`); every app window ([[Web]]); Dye |
| `themes` | Dye, on `SaveThemeOp` | Dye, which lists its themes again |
| `profile` | Dye, on `SetPictureOp` and `RemovePictureOp` | the shell's `Avatar.qml`; Dye |
| `agents` | [[Allay]]'s `HireAgentOp` and `ConfigureAgentOp` (`Crew.Signal`) | the [[Crafter\|Crafter app]]'s gate, which checks again for a hired agent |
| `bell` | the daemon, when a notice is rung, answered, opened or withdrawn (`Signal.Name` in `src/Overworld.Bell`) | the shell's `Bell.qml`, which lists the notices again; every [[Allay]] `Ringer`, in the apps and in Allay's service, which collects its replies |
| `painting` | the [[Painting\|Painting app]]'s `paint`, `restore` and `group` | the Painting window, which lists its paintings again; every `PaintingLender`, whose loans read their painting again while seen |
| `crafter` | `crafter tools`, when one of its writes succeeds (`Toolbox.Signal`) | an open [[Crafter\|Crafter app]], which rebriefs its open chats |
| `crafter-summon` | a second `crafter`, like `crafter summon` (`Presence.Signal`) | the open Crafter window, which opens the chat it was summoned to, or comes forward |

A new signal needs nothing registered. Pick a name, light it, and watch for it.

## See also

- [[Redstone]] for how operations travel between processes
- [[How an operation travels]]
- [[Bell]], the main user of the `bell` signal
