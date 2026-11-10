This page follows one real operation, `pins-add`, from where it is defined to the moment the taskbar redraws. It pins an app to the start menu or the taskbar, and it touches every part on the way: [[Bedrock]], the CLI, MCP, [[Redstone]], the [[Daemon]] and the [[Beacon]].

## 1. Defined once, in Bedrock terms

An operation is an input record, a class that does the work, and a name. The input is a plain record; its descriptions become the CLI's help and the MCP tool's schema (`src/Overworld.Daemon/Pins/AddPin.cs`):

```csharp
internal sealed record AddPin(
    [property: Description("Where to pin the app: menu or taskbar.")]
    string Place,
    [property: Description("Desktop entry id of the app, like firefox.")]
    string App);
```

The class implements `IOperation<TInput, TOutput>` and carries its name in `[Operation]` (`src/Overworld.Daemon/Pins/AddPinOp.cs`):

```csharp
[Operation("pins-add", "Pins an app to the end of the menu or the taskbar, and lists that place's pins.")]
internal sealed class AddPinOp(PinPlaces places, Beam beam) : IOperation<AddPin, IReadOnlyList<string>>
{
    public async Task<Result<IReadOnlyList<string>>> ExecuteAsync(AddPin input, CancellationToken cancellationToken)
    {
        // ... checks the app and the place ...
        var pins = await store.Value.AddAsync(app, cancellationToken);
        if (pins.IsSuccess)
            beam.Light("pins");

        return pins;
    }
}
```

`src/Overworld.Daemon/Program.cs` turns it into an `Operation` with `Operation.From(new AddPinOp(places, beam))`, which reads the attribute and checks the name is kebab-case. That list of operations is the daemon's catalog.

## 2. One program, three doors

The `overworld` program hands its operations to `AppHost.RunAsync` (`src/Overworld.Hosting/AppHost.cs`), which picks a door by its arguments:

- no arguments: run the daemon itself;
- `mcp`: serve the operations as MCP tools over stdin and stdout;
- anything else: the CLI.

In the CLI and MCP doors the operations don't run in this process. `Program.Main` wraps each one in a `RemoteOperation` with a `RedstoneClient`, so they keep their name, description and input type, but executing one sends it to the daemon:

```csharp
var client = new RedstoneClient(SocketPath.Resolve());

return AppHost.RunAsync(
    Command,
    [.. Operations(new Beam()).Select(operation => new RemoteOperation(operation, client))],
    args,
    withoutArgs: RunDaemonAsync);
```

## 3. From words to an operation: the CLI

```sh
overworld pins add --place taskbar --app firefox
```

`CliHost` (`src/Overworld.Cli/CliHost.cs`) takes the words before the first `--option` and joins them with dashes, longest first, until one names an operation: `pins add` becomes `pins-add`. `CommandLine.ReadOptions` (`src/Overworld.Cli/CommandLine.cs`) then turns the options into a JSON object from the input record's properties: `--place` becomes `place`, and a property is required when its constructor parameter has no default. Lists of text take `a,b,c`; options that take an object, like `bell-ring`'s `--ask`, read JSON text. `--help` after an operation prints these options with their descriptions.

The object goes to `Operation.RunAsync`, which reads it into an `AddPin` first. A bad input fails here, in the CLI's own process, with `input.invalid` and exit code 2. A good one reaches `RemoteOperation.ExecuteAsync`. The result is printed as indented JSON; an error prints as `code: message` and exits with 1.

## 4. The same operation over MCP

`overworld mcp` starts `McpHost` (`src/Overworld.Mcp/McpHost.cs`), which makes each operation an `OperationTool`. The tool's name and description are the operation's; its input schema is generated from the input record by `OperationSchema.Of`, with the same descriptions the CLI shows. When an agent calls `pins-add`, the tool passes its arguments to the same `Operation.RunAsync`, and the result comes back as text, or as an error with `isError` set.

`McpHost` can also be handed tools with **presets**, arguments filled in before the agent's, which the agent no longer sees in the schema, and **instructions** for the agent: `crafter tools <folder>` serves Crafter's tools that way, with the project's folder preset, so an agent can start it by command, over stdio, with Crafter closed. What needs an open window, like Crafter's proposals, is served through `McpHttpHost` instead: a local HTTP endpoint where each caller is admitted with a token and sees only its own tools. See [[How a chat works]].

## 5. Across the socket: Redstone

`RemoteOperation` serializes the input and sends one line of JSON to the daemon's Unix socket, usually `$XDG_RUNTIME_DIR/overworld.sock`:

```json
{"operation":"pins-add","input":{"place":"taskbar","app":"firefox"}}
```

In the daemon, `RedstoneServer` reads the line and hands the `Request` to the `Dispatcher` (`src/Overworld.Redstone/Dispatcher.cs`), which finds the operation in its `Catalog` and runs it, this time the real `AddPinOp`. If nothing answers on the socket, the client returns `daemon.not_running` instead. See [[Redstone]].

## 6. The daemon answers and lights the beacon

`AddPinOp` trims the app id, finds the place's `PinStore` and adds the app to `~/.local/share/overworld/pins/taskbar.json` (through [[Chest]]). The answer goes back as one line, `{"result":["firefox", ...]}`, or `{"error":{"code":"pins.unknown_place", ...}}`.

On success it calls `beam.Light("pins")`. The `BeaconServer` writes `{"signal":"pins"}` to everyone connected to `overworld-beacon.sock`. In the [[Shell]], `PinList.qml` listens for that signal and calls `pins-list` again, so the taskbar shows the new pin without polling, whoever added it: a click, the CLI or an agent.

The shell's own clicks take the short way: `Daemon.qml` writes the same request line straight to the socket.
