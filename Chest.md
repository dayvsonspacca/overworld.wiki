Chest is where Overworld keeps its data: plain JSON files, one folder per part, read and written through one small class. It lives in `src/Overworld.Chest` and has two types, `DataDirectory` and `JsonFile<T>`.

## The folder

Every part keeps its data under `~/.local/share/overworld`, in a folder named after it. `DataDirectory.For` builds that path from .NET's local application data folder, which on Linux is `$XDG_DATA_HOME` or `~/.local/share`:

```csharp
public static string For(string name) => Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
    "overworld",
    name);
```

A part asks for its folder by name. The apps pass their own id (`new AppIdentity("dye")`, then `DataDirectory.For(app.Name)`); the [[Daemon]] asks for `pins` and `bell`. `DataDirectory` only builds the path. The folder is created the first time a file is written in it.

## What is kept where

| Folder | Files | Kept by |
|---|---|---|
| `pins` | `menu.json`, `taskbar.json` | the [[Daemon]]'s `PinStore` |
| `bell` | `notices.json` | the [[Bell]]'s `NoticeBoard` |
| `allay` | `agents.json`, `chats/<chat>.json` | `StaffFile` and the service's `Transcripts` in [[Allay]] |
| `dye` | `palettes.json` | `PaletteStore` in the [[Dye\|Dye app]] |
| `painting` | `paintings/<id>.json` | `ArtworkStore` in the [[Painting\|Painting app]] |
| `crafter` | `projects.json`, `preferences.json`, `chats/<folder>-<hash>.json` | `Shelf`, `PreferencesStore`, `ChatStore` in the [[Crafter\|Crafter app]] |

Some data belongs to a project and not to an app, so Crafter writes it inside the project: `<project>/.crafter/todos.json` and `<project>/.crafter/settings.json` (`TodoList`, `SettingsStore`). Those use `JsonFile<T>` too, just at another path.

Sources: `src/Overworld.Daemon/Program.cs`, `src/Overworld.Allay/Hiring/StaffFile.cs`, `src/Overworld.Allay/Remote/Transcripts.cs`, `apps/*/…Desktop/Program.cs`, `apps/Crafter/Overworld.Apps.Crafter/`.

## JsonFile

`JsonFile<T>` holds one value of type `T` in one file. It is built with the path, a function that gives the empty value, and, if you want, a test for when the value counts as empty:

```csharp
public sealed class JsonFile<T>(string path, Func<T> empty, Func<T, bool>? isEmpty = null)
```

The pins and the bell show how a part uses it:

```csharp
private readonly JsonFile<List<string>> _file = new(path, () => []);
private readonly JsonFile<List<Notice>> _file = new(path, () => [], notices => notices.Count == 0);
```

It has three methods, and each one returns a `Result` from [[Bedrock]] or simply finishes:

- **`ReadAsync`** gives the value. A missing file gives the empty value. A file that is not valid JSON for `T` gives the error `file.unreadable`, and nothing is overwritten.
- **`WriteAsync`** replaces the value.
- **`UpdateAsync`** reads, applies a change that returns a `Result<T>`, and writes the new value. If the change fails, the file stays as it was and the error is returned. If the change hands back the same object, nothing is written.

The JSON uses Bedrock's options (`BedrockJson.Options`): camelCase names, indented, nullable annotations respected. A file in Chest therefore looks the same as the input and output of an operation.

## Safe writes

- **One writer at a time.** `WriteAsync` and `UpdateAsync` go through a gate (a `SemaphoreSlim` of one), so two operations that update the same file in the same process take turns. This is what lets `UpdateAsync` read, change and write without losing an update.
- **No half-written files.** The value is written to `<path>.tmp` first, then moved over the real file.
- **Empty means no file.** When `isEmpty` says the value is empty, the file is deleted instead of written. The bell and Crafter's todos use this, so an empty list leaves no file behind.

```csharp
var temporary = path + ".tmp";
await using (var stream = File.Create(temporary))
{
    await JsonSerializer.SerializeAsync(stream, value, BedrockJson.Options, cancellationToken);
}
File.Move(temporary, path, overwrite: true);
```

The gate belongs to the `JsonFile` object, so parts keep one instance per file. Crafter, which has one file per project, keeps them in a `ConcurrentDictionary` keyed by folder (`TodoList.FileOf`, `SettingsStore.FileOf`).

## Not in Chest

Settings that other programs read live in `~/.config`, not in Chest. The theme worn (`~/.config/overworld/theme.json`) and the theme files are linked there by [[Seed]] and changed by the [[Dye|Dye app]]; see [[Themes]].
