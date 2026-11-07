Redstone carries operations between processes, `src/Overworld.Redstone`. The [[Daemon]] runs the environment's operations; the CLI, the MCP server and the apps send them to it through Redstone and get the answer back, without knowing they crossed a process.

## The transport

Redstone speaks over a Unix domain socket, one line of JSON each way. The socket's place comes from `SocketPath.Resolve` (`SocketPath.cs`):

```csharp
public static string Resolve(string name = "overworld")
{
    var runtime = Environment.GetEnvironmentVariable("XDG_RUNTIME_DIR");
    var directory = Path.IsPathRooted(runtime) ? runtime : Path.GetTempPath();

    return Path.Combine(directory, $"{name}.sock");
}
```

So the daemon usually listens on `/run/user/<uid>/overworld.sock`. The [[Beacon]] uses the same function with the name `overworld-beacon`, and the [[Shell]]'s `Daemon.qml` works out the same path on its own.

## Requests and responses

A `Request` names an operation and carries its input; a `Response` carries a result or an [[Bedrock]] `Error`, never both (`Request.cs`, `Response.cs`):

```csharp
public sealed record Request(string Operation, JsonNode? Input = null);

public sealed record Response(JsonNode? Result = null, Error? Error = null)
```

`RedstoneJsonContext` serializes them in camelCase and leaves out nulls, so on the wire they look like:

```json
{"operation":"pins-list","input":{"place":"menu"}}
{"result":["firefox","kitty"]}
{"error":{"code":"operation.unknown","message":"There is no operation 'pins-lst'."}}
```

Any program that can write a line to a socket can call the daemon, which is how the Quickshell shell does it.

## The server

`RedstoneServer` (`RedstoneServer.cs`) listens on the socket. `Start()` binds it; if the socket file already exists, it first tries to connect: when something answers, it throws `AlreadyRunningException` (the daemon exits with code 3), and when nothing does, it deletes the stale file. `RunAsync` accepts clients until it is cancelled, and serves each one on its own, line by line, so a client can keep one connection open and send many requests. `Dispose` closes the socket and deletes its file.

A line that isn't a valid request is answered with `request.invalid`. A valid one goes to the `Dispatcher`.

## The dispatcher

`Dispatcher` (`Dispatcher.cs`) holds the daemon's operations in a [[Bedrock]] `Catalog` and runs the one a request names:

```csharp
if (_catalog.Find(request.Operation) is not { } operation)
    return Response.Failure(new Error("operation.unknown", $"There is no operation '{request.Operation}'."));

var result = await operation.RunAsync(request.Input ?? new JsonObject(), token);
```

A missing input counts as `{}`. If the operation throws, the dispatcher logs the exception and answers `operation.crashed`, so one broken operation doesn't take the daemon down.

## The client

`IRedstoneClient` has one method, `SendAsync(Request, CancellationToken)`, and `RedstoneClient` (`RedstoneClient.cs`) implements it: it connects, writes the request, reads one line back, and closes. It never throws for a missing or broken daemon; it answers with an error instead:

- `daemon.not_running` when nothing answers on the socket;
- `daemon.invalid_response` when the daemon closes without answering, or answers with something that isn't a response.

## RemoteOperation

`RemoteOperation` (`RemoteOperation.cs`) is what makes the trip invisible. It wraps a real `Operation`, keeping its name, description and input type, but runs it by sending it:

```csharp
public override async Task<Result<object?>> ExecuteAsync(object input, CancellationToken cancellationToken)
{
    var request = new Request(Name, JsonSerializer.SerializeToNode(input, InputType, BedrockJson.Options));
    var response = await client.SendAsync(request, cancellationToken);

    return response.Error is { } error
        ? Result.Failure<object?>(error)
        : Result.Success<object?>(response.Result);
}
```

The `overworld` program wraps all of the daemon's operations this way for its CLI and MCP doors. Since `Operation.RunAsync` reads the input before `ExecuteAsync` is called, a bad input is caught in the caller's process and never reaches the socket.

Other parts build on the client too: `BeaconClient` lights a signal by sending `beacon-light`, and [[Bell]] has its own client in the same way.

## Ping

Redstone brings one operation of its own, `ping`, which answers `"pong"` while the daemon is running:

```sh
overworld ping
```

See [[How an operation travels]] for a full trip, from `overworld pins add` to the taskbar.
