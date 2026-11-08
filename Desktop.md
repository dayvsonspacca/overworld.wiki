`src/Overworld.Desktop` is what every Overworld app window shares: the frame around it, the controls and their styles, the command palette, and the theme. An app built on it only brings its own content; the [[Crafter|Crafter app]], the [[Allay|Allay app]], the [[Dye|Dye app]] and the [[Painting|Painting app]] all start the same way.

## Starting a window

An app hands `DesktopHost.Run` its identity and a function that builds its content. The function receives a `Frame`, which carries the window's `CommandBook` and its `TitleBar` (`Frame.cs`, `DesktopHost.cs`).

```csharp
return DesktopHost.Run(app, frame =>
{
    var view = new DyeView { DataContext = dye };
    DyeView.Dress(frame, dye);
    return view;
}, args);
```

`DesktopHost` builds a 960×640 window without system decorations, puts the title bar on top and the content below it, with the command palette laid over the content. It prefers Wayland, with the app's name as its app id, and turns off Avalonia's IBus integration unless `AVALONIA_IM_MODULE` is set, so dead keys like á and õ compose.

## Leaving

On Wayland a window stays on screen until its process exits, even once it is closed, so anything an app does after its window closes leaves a dead window there that Hyprland calls not responding. What an app must do before it goes, it adds to its frame's `Leaving` (`Frame.cs`):

```csharp
frame.Leaving.Add(async token =>
{
    await ringer.WithdrawAllAsync(token);
    workshop.CloseAll();
});
```

When the window is asked to close, `DesktopHost` holds it open, still answering, runs everything in `Leaving` at once and closes it when all of it is done, or after two seconds at most, cancelling the token. With nothing in `Leaving`, the window closes at once.

## The title bar

`Windowing/TitleBar.cs` shows the app's icon and its `Title` (the app's name, capitalised, from `AppIdentity`), with an optional `Subtitle`. An app can bind a new title; the window's title follows it. `Leading` and `Trailing` take any content, so each app adds its own buttons: Dye puts three chips on the right, Crafter binds title and subtitle to what it shows (the open chat, the project or Preferences) and adds a toggle for the chats list on the left.

Dragging the bar moves the window. Under Hyprland (`WindowManager` checks `HYPRLAND_INSTANCE_SIGNATURE`) the bar gets the `:tiles` pseudo-class and hides minimise and maximise, leaving only close; elsewhere a double click maximises.

## Controls

`Themes/Controls.axaml` styles the controls the apps use, all from the theme's resources:

- **Buttons** by class: `primary` and `ghost` for actions, `icon` for a glyph button, `chip` for a pill, `tab` for a tab. `icon`, `chip` and `tab` take `chosen` to mark the current one.
- **Text and combo boxes**: `TextBox` (with `invalid`) and `ComboBox`. `TextField` wraps a text box with a `Label`, `Placeholder`, `Hint` and `Error`; an error sets `:invalid`.
- **`Modal`**: a titled dialog over a backdrop. Escape, the close button or a click on the backdrop raise `Dismissed`, unless `IsDismissible` is false; then it holds the whole app, shortcuts included, until it goes away. `IsCompact` makes it smaller.
- **`StatusBar`**: a strip with `Leading` and `Trailing` content.
- **`Sidebar`** and **`SidebarSection`** for a list on the side.

## Text selectable across blocks

Read-only text in a window can be selected like a page, across many blocks at once. `Text/TextPage.cs` is a scroll viewer that owns a `TextSelection`; each block inside is a `SelectableText`. The selection handles the pointer, Ctrl+A, Ctrl+C and a Copy / Select all context menu; Ctrl+Home and Ctrl+End go to the top and bottom. When copying, blocks join with a tab when they share a `Row` (a space after an `IsMarker` block, like a bullet), a line break when they share a `Group`, and a blank line otherwise. `Links` mark spans that open their URL when clicked without dragging.

## The command palette

Every window has a palette (`Commands/CommandPalette.cs`). Ctrl+Shift+P shows every command; Ctrl+/ (or Ctrl and keypad /) shows only those with a shortcut. Typing filters by the title's letters in order; arrows move, Enter runs, Escape or a click outside closes it.

The palette lists the app's commands first, then the ones every window has (`CommandBook.Basics`, in the group "Everywhere"): copy, select all, undo, close a dialog, go to the start or end of a page, and the two palette shortcuts.

An app registers its commands in the frame's book, with a title, a group and, optionally, keys:

```csharp
frame.Commands.Add("Palettes", Window, () => dye.ShowPalettesCommand.Execute(null), "Ctrl+1");
frame.Commands.Add("Themes", Window, () => dye.ShowThemesCommand.Execute(null), "Ctrl+2");
```

`Shortcut.Of` parses keys like `Ctrl+Shift+N`, and allows two steps, like `Ctrl+K Ctrl+O`. The `Keymap` runs the matching command when its keys are pressed, waiting for the second step when a command has one. Keys are ignored while the palette is open or a modal that can't be dismissed is showing.

## The item frame

`Framing/ItemFrame.cs` shows one app's thing inside another, like a painting in a Crafter chat (see [[How an app opens inside another]]). It is a card: a header with a chip naming the app that lends the thing (`Source`), its `Title` and an expand button, shown only when `ExpandCommand` is set; below, the `Item` on a stage of fixed height, `StageHeight`, 320 by default.

The item lives only while the frame is seen, since a lent web page costs a process of its own:

- placed in sight, the frame shows its item at once; scrolled into sight, it waits for the scrolling to pause (150 ms, or a few times that while scrolling on slowly), so frames only flicked past never come alive. It counts as seen up to `Reach`, 240 px, out of the viewport;
- out of sight for a second, or hidden with something that holds it, it lets the item go and shows only its surface;
- `IsSeen` says which, and binds one way to the source, so what the frame shows can follow it.

The wheel over a frame scrolls the scroll viewer that holds it rather than the item, so a live page never traps the scrolling as it passes under the pointer.

## The agent icon

`Agents/AllayIcon.cs` draws the Allay picture recoloured to an agent's colour: set `Color` to a hex and `Tint` shifts the hue, saturation and value of its coloured pixels toward it, keeping the shading. The Allay app shows each agent with it, and Crafter shows it on the cover it puts up until an agent is ready (see [[Allay]]).

## The theme

`Theming/ThemeResources.cs` reads `~/.config/overworld/theme.json` when the app starts and turns it into resources: `<Role>Color` and `<Role>Brush` for each colour, `FontSize<Name>`, `Radius<Name>`, `Space<N>` and `MonoFont`. A light background picks Overworld's light variant of the Fluent theme, a dark one the dark. Without the file the app stops and asks you to run `just seed`. See [[Themes]].

`OverworldApplication` then watches the [[Beacon]]. When the `theme` signal is lit, it rereads the file, repaints every colour and switches between light and dark, so an open window wears a newly applied theme right away. Only the colours change live; sizes, radii and spacing are read at start.

```csharp
if (signal == "theme")
{
    theme.Reload();
    Wear(theme);
}
```
