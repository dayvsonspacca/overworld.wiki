Every Overworld app draws its window as a page of HTML. The app keeps its logic and its view models in C#; `src/Overworld.Web` serves a page that shows them and mirrors every change to it, and **Glass**, a native window of its own, draws the page. The [[Crafter|Crafter app]], the [[Allay|Allay app]], the [[Dye|Dye app]] and the [[Painting|Painting app]] all start the same way.

Three parts make it up:

- **The host**, in C# (`src/Overworld.Web`): `WebHost`, `Page`, the mirror and the page server.
- **Glass** (`src/Overworld.Glass`): the window, a small Tauri program in Rust, `overworld-glass`.
- **The kit** (`src/Overworld.Web/Kit`): the npm package `@overworld/kit`, with the components every page draws with, the hooks that read the mirror, the theme and the Vite config.

Pages are React and TypeScript, built by Vite. Overworld drew its windows with Avalonia before; the move let each app lean on what the web already does well, and made a painting a plain `iframe` (see [[How an app opens inside another]]).

## Starting a window

An app hands `WebHost.Run` its identity and a function that gets the `Page` and shows its root view model (`WebHost.cs`). This is all of Allay's window:

```csharp
withoutArgs: () => Task.FromResult(WebHost.Run(app, page =>
{
    var agents = new AgentsViewModel(list, check, hire, configure, measure, TimeProvider.System);
    _ = agents.LoadAsync(CancellationToken.None);
    page.Show(agents);
})));
```

`WebHost.Run`:

1. starts a `Loop` (`Mirroring/Loop.cs`), the one thread, "Overworld UI", where the view models live and everything the page asks for runs;
2. starts a `PageServer` on a free port of `127.0.0.1`, with a random key in its address, serving the built page from the app's `wwwroot`;
3. follows the [[Beacon]] for the theme;
4. starts the Vite dev server too, when the app runs under `just dev` (see below);
5. opens Glass on the page's address and waits until it closes.

If Glass can't be started, the app says `overworld-glass could not be started; run just seed, or open <address> by hand` and exits with 1.

## The page

`Page.cs` is what the app holds of its window:

- `Show(root)` puts a view model on the page.
- `Handle(name, handler)` answers what the page asks by name, like Dye's `picture` with a picked file, or Crafter's `attach`. Every page can ask `open-link`, which opens an `http`, `https` or `mailto` link in the system's browser with `xdg-open`.
- `Emit(name, data)` sends the page an event; `Summon()` emits `summon`, which brings the window forward.
- `IsActive`, `Activated` and `Deactivated` follow whether the window has focus, so an app can keep its notices quiet while it is seen.
- `Leaving` holds what the app must do before it goes.

## The mirror

`Mirroring/Mirror.cs` mirrors C# view models to the page. It walks the root and everything it reaches and sends each object once, with an id, its type, its properties and its commands, each command with whether it can run now. It listens to `INotifyPropertyChanged` and `INotifyCollectionChanged`, so a changed property or list goes out on its own; `PageServer` gathers changes for 16 ms and sends them in one batch over a WebSocket.

Only an object that notifies is sent once and referred to by `$ref`; any other, like a plain record, goes inline in its parent, so a view model the page finds by id, with `useObj` or `idOf`, must be an `ObservableObject`. Dates go as ISO 8601, which `new Date()` reads anywhere.

The page answers on the same socket:

| Message | What it does |
|---|---|
| `call` | runs a command, like `SaveCommand`, with its argument |
| `set` | sets a property with a public setter |
| `invoke` | calls a public method, waits for its task and answers with the result |
| `ask` | asks one of the page's handlers |
| `focus` | tells whether the window has focus |
| `log` | writes a line to the app's console |

An object the page sends back by its `$ref` is the very object it got, found by id. Bytes, like a picture, go by address, not inline: the mirror sends `{ "$blob": id }` and the page loads `/blob`. A local picture is read through `/file`. Both, and the socket, need the page's key; the socket also refuses any origin but its own, or Vite's under `just dev`.

What can't be read safely stays out: a pending `Task`, anything past eight levels deep, and the properties an app hides with `Mirror.Ignore<T>(…)`, like the whole conversation behind a chat, of which the page only needs what is shown.

## Leaving

Glass closes the moment it is asked to, so there is never a dead window on screen. Then the app runs everything in its page's `Leaving` at once, and exits when all of it is done, or after two seconds at most (`WebHost.Patience`), cancelling the token:

```csharp
page.Leaving.Add(async token =>
{
    await ringer.WithdrawAllAsync(token);
    workshop.LeaveAll();
});
```

That is Crafter's: it withdraws the notices it rang and leaves its chats to Allay's service.

## Glass

`overworld-glass` (`src/Overworld.Glass/src/main.rs`) is the window every app opens. `WindowProcess` (`Windowing/WindowProcess.cs`) starts it with the app's name, its title, the page's address, its icon and the app's process id:

```sh
overworld-glass --app <name> --url <url> [--title <title>] [--icon <png>] [--parent <pid>]
```

- It opens a 960×640 window, at least 480×320, without decorations: the page draws its own title bar.
- The app's name becomes the window's program name, so Hyprland and the taskbar know it as `dye` or `crafter`, the same as its desktop entry's `StartupWMClass`.
- It checks every half second that the parent process is still there, and quits once its app is gone.
- It sets GTK's input method to `OVERWORLD_IM_MODULE`, or `gtk-im-context-simple`, so dead keys like á and õ compose in place without IBus flashing a window.
- It carries Tauri's dialog plugin, so a page can open the system's file chooser (`choose` in the kit).

On Linux, Tauri draws the page with WebKitGTK. `WindowProcess` looks for Glass in `$OVERWORLD_GLASS`, next to the app, in `~/.local/share/overworld/glass`, and last on the `PATH`. [[Seed]] builds it with cargo and installs it there.

## A page

Each app's page lives in the `web/` folder of its `.Desktop` project: `index.html`, `src/main.tsx`, `package.json` and `vite.config.ts`. The root `package.json` makes them npm workspaces, with the kit and the chat package:

```json
"workspaces": [
  "src/Overworld.Web/Kit",
  "src/Overworld.Web/Chat",
  "apps/Painting/Overworld.Apps.Painting.Desktop/web",
  …
]
```

A page reads the mirror with the kit's hooks (`Kit/src/mirror.ts`): `useRoot()`, `useObj(ref)`, which gives an object's properties as `p` and its commands as `c`, and `useList(ref)`. It acts with `run(o, 'SaveCommand', arg)`, `can(o, 'SaveCommand')`, `put(o, 'Name', value)`, `invoke(o, 'PreviewAsync', id)` and `ask(name, arg)`, and hears events with `on(name, handler)`. `boot(App)` connects, follows `theme` and `summon`, and draws the app inside the command book:

```tsx
function Agents({ root }: { root: any }) {
  const agents = useObj(root);
  useCommands([{ title: 'Check every agent again', group: 'Agents', keys: 'Ctrl+R', run: () => run(obj(root), 'CheckAllCommand') }], [root]);
  …
}

boot(Agents);
```

## The components

The kit's look is called Glass too, after the window it is drawn on: plain CSS in `Kit/src/glass.css` and `base.css`, with the components in `Kit/src/ui.tsx`, so every app shares one look.

- **Buttons**: `Button` by `kind`, `primary`, `ghost`, `chip`, `tab` or `danger-ghost`, with `chosen` for the current one, `keys` for its keycap and an optional `count`; `IconButton`, a glyph from `glyphs` with its title as a tooltip; `CopyButton`.
- **Fields**: `TextField`, with a `label`, `placeholder`, `hint` and `error`; Enter on a field with an error shakes it instead of going on, and a multiline field sends on Ctrl+Enter. `SearchField` is a text field with a magnifier.
- **`Picker`**: the combo box. It filters its choices as you type, shows them in groups, and moves with the arrows, picks with Enter and closes with Esc.
- **`TitleBar`**: the app's icon, a breadcrumb (title › subtitle, or `steps` that can be clicked, as Painting's are), `leading` and `trailing` content and the window buttons. Dragging it moves the window. Under Hyprland the page server adds `tiles=1` to the address, and only close is shown; elsewhere a double click maximises.
- **`Sidebar`** and **`Section`**, with a title, a count and actions, for a list on the side; **`Timeline`** and **`TimelineDay`** for a list by day.
- **`StatusBar`**, with a sweep while busy and a dot for the state; **`Ticker`**, **`RingGauge`** and **`Progress`**.
- **`Modal`**: a titled dialog over a scrim, with actions; Esc, a click outside or its close button call `onClose`.
- **`ItemFrame`**: one app's thing inside another (below).
- **`AllayIcon`**: the Allay picture recoloured to an agent's colour, keeping its shading, in one of five states: `idle`, `thinking`, `working`, `waiting` and `done`. The Allay app shows each agent with it, and every chat shows it beside the agent's words.
- **`Prose`**: Markdown with tables and highlighted code. A code block copies with one click, a `markdown` block shows a preview and its source, and a link opens in the browser through `open-link`.

`Kit/src/window.ts` holds the rest: the window's controls, `choose` for the file chooser, `localFile` and `blob` for pictures, `pickFile`, and `hex`, which turns Overworld's `#AARRGGBB` into CSS.

## The command palette

Every page has a palette (`Kit/src/commands.tsx`). Ctrl+Shift+P shows every command; Ctrl+/ only those with a shortcut. Typing filters by group and title; arrows move, Enter runs, Esc closes. A command with `choices` opens a list of its own: Tab or Enter goes in, Backspace comes back.

A command can belong to a **scope**, typed as a prefix: `>` commands, `@` chats, `/` skills and `#` files. When the commands shown come from more than one scope, chips under the search pick one.

A page adds its commands with `useCommands`, each with a title, a group and, optionally, keys and a `when`:

```tsx
useCommands([
  { title: 'Palettes', group: 'Window', keys: 'Ctrl+1', run: () => run(obj(root), 'ShowPalettesCommand') },
  { title: 'Themes', group: 'Window', keys: 'Ctrl+2', run: () => run(obj(root), 'ShowThemesCommand') },
], [root]);
```

Keys are like `Ctrl+Shift+N`, or two steps like `Ctrl+K Ctrl+O`; the command book waits for the second. A shortcut of a bare key, without Ctrl or Alt, doesn't fire while you type in a field, except Esc.

## The item frame

`ItemFrame` shows one app's thing inside another, like a painting in a Crafter chat (see [[How an app opens inside another]]). It looks like a small window of its own: a bar with the app that lends the thing (`source`), its `title`, any `actions`, and buttons to open or expand it; below, the thing on a stage 320 px high by default.

The thing lives only while the frame is seen, since a live page costs memory:

- scrolled into sight, the frame waits 150 ms before it shows its thing, so frames only flicked past never wake; it counts as seen up to 240 px outside the view;
- out of sight for a second, it lets the thing go and says it is asleep, "comes alive when seen";
- `onSeen` tells the host which, so the loan behind it knows whether to follow its changes.

## The theme

The page server serves the theme worn as CSS at `/theme.css` (`Serving/ThemeSheet.cs`), read from `~/.config/overworld/theme.json`: a `--<role>` variable for each colour, `--mono`, `--fs-<name>` for type sizes, `--r-<name>` for radii, `--s-<n>` for spacing, and `color-scheme` light or dark after the background. A missing or broken theme falls back to a dark scheme. See [[Themes]].

`WebHost` watches the [[Beacon]]. When `theme` is lit, it tells the page, which loads the sheet again, so an open window wears a newly applied theme right away, sizes and spacing included. Every signal also reaches the page as a `signal` event.

## Building a page

Each `.Desktop` project imports `src/Overworld.Web/Page.targets`, so `dotnet build` builds its page:

- it runs `npm ci` at the root of the repository once, when `node_modules` isn't installed;
- it runs `npm run build` (`vite build`) in the page's folder only when one of its sources changed: the page, the kit, the chat package or the root `package.json`;
- it copies `web/dist` into the program as `wwwroot/app`, next to the kit's `wwwroot/kit/allay.png`.

So publishing an app publishes its page with it. `page()` in `Kit/vite.ts` is every page's Vite config; a page can add plugins, as Dye, Painting and Crafter add Tailwind:

```ts
import tailwind from '@tailwindcss/vite';
import { page } from '@overworld/kit/vite';

export default page([tailwind()]);
```

## Live from Vite

```sh
just dev crafter
```

runs an app from its sources, against its real data, with its page live from Vite, so saving a file redraws the window. The recipe sets `OVERWORLD_WEB_DEV` to the app's `web` folder and runs the `.Desktop` project with `-p:OverworldDev=true`, which skips building the page. `DevServer` (`Serving/DevServer.cs`) starts `npm run dev` on a free port, with `OVERWORLD_HOST` set to the page server; Vite proxies `/ws`, `/theme.css`, `/blob`, `/file`, `/kit` and `/icon.png` to the app, and Glass opens Vite's address.

Two more variables help when a page misbehaves: `OVERWORLD_WEB_DEBUG` has the page log its text to the app's console, and `OVERWORLD_WEB_TRACE` logs every message the page sends.

## The chat

What draws an agent's chat is shared too: `src/Overworld.Allay.Presentation` in C# and the `@overworld/chat` package in `src/Overworld.Web/Chat`. See [[How a chat works]].
