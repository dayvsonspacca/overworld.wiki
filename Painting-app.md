Painting is where agents show a page of HTML: a mockup, a chart, a table too wide for words, the design of a new component before it is built. It is Overworld's take on artifacts. Its code lives in `apps/Painting`; it runs as `overworld:painting`.

## Paintings

A painting is an `Artwork` (`Artworks/Artwork.cs`): an id, a title, its HTML and when it was painted. Painting keeps them in `~/.local/share/overworld/painting/paintings.json` (see [[Chest]]).

## The window

The window is the shared title bar, with the painting's title as its subtitle, and the page filling the rest (`PaintingView.axaml`). It shows the painting painted last, and redraws when the `painting` signal is lit on the [[Beacon]], so an agent painting from a terminal or a chat sees it appear at once.

The page is drawn by `ArtworkCanvas` (`Overworld.Apps.Painting.Views/ArtworkCanvas.cs`): WebKitGTK through Avalonia's `NativeWebView`, drawn **offscreen**. WebKitGTK embedded as a window of its own needs X11; drawn offscreen, it runs inside the Wayland window every app has. A page that stops changing leaves its first frame unshown until something redraws the view, so the canvas redraws itself once, a moment after the page has loaded.

## Operations

| Command | What it does |
|---|---|
| `overworld:painting paint --title <t> --html <html>` | Paints a new page, and lights `painting`. |
| `overworld:painting paint --title <t> --file <path>` | The same, reading the page from an HTML file. |
| `overworld:painting paint --id <id> --html <html>` | Changes a painting already there, keeping its title unless a new one is given. |
| `overworld:painting show [--id <id>]` | One painting with its HTML, or the one painted last. |

**Paint** (`PaintArtworkOp.cs`) takes the page as `html` or as a `file`, one of them; a new painting needs a title. It gives back the whole painting, id included, which is what an agent passes to paint again and what lets another app know the painting when it shows up (see [[How an app opens inside another]]).

## Lent to other apps

Painting lends its paintings, so an app can show one inside itself, like a page in a [[Crafter|Crafter app]] chat. `PaintingLender` (`Overworld.Apps.Painting.Presentation/Lending`) knows a painting in what an operation gave back by its shape, `{ id, title, html, painted }`, and lends a `PaintingLoan`, keyed `painting:<id>`.

A loan stays up to date while it is seen. When it is first seen, it reads its painting again by its id, since what the other app kept may be older; while seen, it redraws whenever `painting` is lit. Out of sight it lets the signals go by, and when seen again it reads the painting only if one was repainted meanwhile. `PaintingLoanView` draws the loan with the same `ArtworkCanvas` as the window.

## The code

- `Overworld.Apps.Painting`: the paintings, their store and the operations, built on [[Bedrock]], [[Beacon]] and [[Chest]].
- `Overworld.Apps.Painting.Presentation`: the window's view model and the lender.
- `Overworld.Apps.Painting.Views`: `ArtworkCanvas` and `PaintingLoanView`, which other apps reference to draw a painting.
- `Overworld.Apps.Painting.Desktop`: the window and `Program.cs`.
- `Overworld.Apps.Painting.Tests` and `Overworld.Apps.Painting.Presentation.Tests`.
