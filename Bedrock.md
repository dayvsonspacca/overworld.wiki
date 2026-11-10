Bedrock is the core every other part is built on, `src/Overworld.Bedrock`. It knows nothing about sockets, windows or agents. It holds five things: operations, the catalog that names them, results and errors, the one JSON shape they all speak, and lending.

## Operations

An operation is something Overworld can do, defined once with its input and its result. You write two types: an input record and a class that implements `IOperation<TInput, TOutput>` (`Operations/IOperation.cs`):

```csharp
public interface IOperation<in TInput, TOutput>
{
    Task<Result<TOutput>> ExecuteAsync(TInput input, CancellationToken cancellationToken);
}
```

The class names itself with `[Operation(name, description)]` (`Operations/OperationAttribute.cs`). The smallest one is the daemon's `ping` (`src/Overworld.Redstone/PingOp.cs`):

```csharp
[Operation("ping", "Answers pong while the daemon is running.")]
public sealed class PingOp : IOperation<Ping, string>
{
    public Task<Result<string>> ExecuteAsync(Ping input, CancellationToken cancellationToken) =>
        Task.FromResult<Result<string>>("pong");
}
```

The input record's properties are the operation's options. A `[Description]` on each one is what the CLI's `--help` and the MCP tool's schema show; a constructor parameter without a default is required.

## Operation, the untyped view

Hosts don't know your types, so they work with the abstract class `Operation` (`Operations/Operation.cs`). It has a `Name`, a `Description` and an `InputType`, and two ways in:

- `ExecuteAsync(object input, ...)`, which subclasses implement;
- `RunAsync(JsonNode? input, ...)`, which hosts call: it reads the JSON into the input type, runs the operation and writes the result back as JSON.

`Operation.From(IOperation<TInput, TOutput>)` turns your class into an `Operation<TInput, TOutput>`. It reads the `[Operation]` attribute, and throws if there is none or if the name isn't kebab-case, like `add-color` or `pins-add`. Kebab-case is what lets the CLI speak the name as words, `pins add`.

Because `Operation` is abstract, other parts can stand in for an operation. [[Redstone]]'s `RemoteOperation` keeps the name, description and input type of a real one but sends it to the daemon to run.

## The catalog

`Catalog` (`Operations/Catalog.cs`) is a list of operations that can be found by name. It refuses two operations with the same name:

```csharp
public Catalog(IEnumerable<Operation> operations)
{
    All = [.. operations];

    if (All.GroupBy(operation => operation.Name).FirstOrDefault(group => group.Count() > 1) is { } repeated)
    {
        throw new ArgumentException($"Two operations are named '{repeated.Key}'.", nameof(operations));
    }

    _byName = All.ToDictionary(operation => operation.Name);
}
```

`All` lists them and `Find(name)` returns one or `null`. The CLI, the MCP host and Redstone's `Dispatcher` each build one from the operations they are given.

## Results and errors

Operations don't throw for things that can go wrong; they return a `Result<T>` (`Results/Result{T}.cs`), which holds either a value or an `Error`:

```csharp
public sealed record Error(string Code, string Message);
```

The code is a dotted name, like `pins.unknown_place` or `input.invalid`; the message is a sentence for a person. `Result<T>` has `IsSuccess`, `Value` and `Error`; asking a failed result for its value, or a successful one for its error, throws. Both a `T` and an `Error` convert to `Result<T>` implicitly, so an operation simply returns one or the other:

```csharp
if (app.Length == 0)
    return new Error("pins.app_empty", "A pin needs an app id, like firefox.");
```

The static `Result.Success(value)` and `Result.Failure<T>(error)` do the same where the type must be spelled out. Exceptions are left for bugs: if an operation crashes inside the daemon, the `Dispatcher` logs it and answers `operation.crashed`.

## The one JSON shape

Every door into an operation speaks JSON, and `BedrockJson` (`Json/BedrockJson.cs`) makes sure they speak the same one. `BedrockJson.Options` starts from the web defaults (camelCase names) and adds:

- nullable annotations and required constructor parameters are respected, so a missing `app` is an error, not a `null`;
- numbers may be read from strings;
- output is indented, with relaxed escaping.

`BedrockJson.ReadInput(json, inputType)` reads an input with these options and returns `input.invalid` when it can't, which the CLI turns into exit code 2. Since `RunAsync` always goes through it, a result from the CLI, an MCP tool or the daemon socket looks the same.

## Apps

`AppIdentity` (`Apps/AppIdentity.cs`) names an app: `new AppIdentity("dye")` has the `Command` `overworld:dye`, the name its program is linked as on the PATH, and the `Title` `Dye`.

## Lending

An app can show another app's thing inside itself, like a painting in a Crafter chat. The two apps don't reference each other, so what they agree on lives here (`Lending/`):

```csharp
public interface ILoan : INotifyPropertyChanged
{
    string Key { get; }

    string Source { get; }

    string Title { get; }

    bool IsLive { get; set; }
}

public interface ILender
{
    ILoan? Lend(JsonElement said);
}
```

A lender gets what an operation gave back, read as JSON, and lends a loan when it knows one of its app's things in it. The `Key` names the thing across every loan of it, like `dye:palette:<name>` or `painting:<id>:<version>`, so a host shows it once; `IsLive` is set by the host while it shows the loan. See [[How an app opens inside another]].

See [[How an operation travels]] for one operation followed through every part.
