Painting is where agents show a page of HTML: a mockup, a chart, a table too wide for words, the design of a new component before it is built. It is Overworld's take on artifacts. Every painting keeps its versions, so going back is one click, and paintings are grouped, so a design is one card however often it was painted. Its code lives in `apps/Painting`; it runs as `overworld:painting`.

## Paintings

A painting is an `Artwork` (`Artworks/Artwork.cs`): an id, a title, an optional group and its **versions**, oldest first. Each `ArtworkVersion` is a number counting from 1, its HTML and when it was painted:

```csharp
public sealed record Artwork(Guid Id, string Title, ArtworkGroup? Group, IReadOnlyList<ArtworkVersion> Versions)
```

Painting a painting again by its id adds a version and keeps the earlier ones, so a chat that showed it earlier never changes under the reader. Groups are a fixed list, `ArtworkGroup`, with only `Design` for now: the design of a screen, a component or an app.

What the operations give back is a `Canvas` (`Artworks/Canvas.cs`): one version of one painting, with its id, title, group, the version's number, how many versions there are, when it was painted and, when it was asked for, its HTML.

## Where they are kept

`ArtworkStore` keeps one file per painting, `~/.local/share/overworld/painting/paintings/<id>.json` (see [[Chest]]). Paintings used to share one `paintings.json`; the store reads that file once, makes each painting its own file with the old page as its first version, and renames it `paintings.json.migrated`.

## The window

The window drills down from the groups to a group's paintings to a painting's versions (`PaintingViewModel.cs`, `web/src/main.tsx`):

- **Home** shows each group as a card with a mosaic of its latest paintings and how many it holds; paintings without a group sit in "Without a group".
- **A group** lists its paintings, newest first, each a preview with a stack behind it when it has more versions, its title, how many versions and when it was painted. One painted since the window last listed them is marked `New`, with its version.
- **A painting** fills the window. With more than one version, a strip at the foot steps through them: ‹ and ›, or the arrow keys, a button per version, and **Latest** when an older one is shown.

The title bar is a breadcrumb, Painting › Design › the painting with its version, each step a link back; Esc goes back one level. Previews load only as they scroll into sight. The window lists the paintings again when the `painting` signal is lit on the [[Beacon]], so an agent painting from a terminal or a chat sees it appear at once.

A page is drawn in a plain `iframe` with its HTML as `srcdoc`, sandboxed but free to run its own scripts, in the window as in the apps it is lent to (see [[Web]]).

## The agent in the corner

Like [[Dye|Dye app]], Painting has a chat in a bubble: the Allay in the corner, opened with a click or Ctrl+J. It is a disposable chat that ends when Painting closes (see [[How a chat works]]). `Agents/PaintingBrief.cs` briefs it with what a painting is, to paint whole pages with their styles inline and to use the Design group for designs, and hands it Painting's own operations by command, `overworld:painting mcp`. `list` and `show` are free; `paint`, `restore` and `group` ask first. A painting it shows appears in an item frame in the chat, and a request rings the [[Bell]] from `painting`, with a toast only when the window is away.

## Operations

| Command | What it does |
|---|---|
| `overworld:painting paint --title <t> --html <html>` | Paints a new page, and lights `painting`. |
| `overworld:painting paint --title <t> --file <path>` | The same, reading the page from an HTML file. |
| `overworld:painting paint --id <id> --html <html>` | Paints a painting again as its next version, keeping its title and group unless new ones are given. |
| `overworld:painting show [--id <id>] [--version <n>]` | One version of a painting with its HTML: the latest, or the one asked for; the one painted last without an id. |
| `overworld:painting list [--group Design]` | Every painting, or a group's, the one painted last first, each with its latest version and how many it has, without HTML. |
| `overworld:painting restore --id <id> --version <n>` | Goes back to an earlier version by painting it again as the newest, so none is lost. |
| `overworld:painting group --id <id> [--group Design]` | Puts a painting in a group, or takes it out without `--group`, without a new version. |

**Paint** (`PaintArtworkOp.cs`) takes the page as `html` or as a `file`, one of them, and an optional `group`; a new painting needs a title. It gives back the latest canvas, id included, which is what an agent passes to paint again and what lets another app know the painting when it shows up (see [[How an app opens inside another]]). Paint, restore and group light `painting`.

## Lent to other apps

Painting lends its paintings, so an app can show one inside itself, like a page in a [[Crafter|Crafter app]] chat. `PaintingLender` (`Overworld.Apps.Painting.Presentation/Lending`) knows a painting in what an operation gave back by its shape, an `id`, a `title` and `painted`, and lends a `PaintingLoan` pinned to the version it names, keyed `painting:<id>:<version>`. A painting painted again is a new version with a key of its own, so it shows in a new frame, and the earlier frame keeps what it showed.

A loan stays up to date while it is seen. When it comes into sight it reads its version by id, the first time, since what the other app kept may lack the HTML, and again whenever a painting was repainted meanwhile; while seen, it reads again whenever `painting` is lit, so it learns of newer versions. `PreviousCommand` and `NextCommand` step it through the painting's other versions; the frame says which one it shows and whether a newer one exists.

## The code

- `Overworld.Apps.Painting`: the paintings, their store and the operations, built on [[Bedrock]], [[Beacon]] and [[Chest]], and the agent's brief in `Agents/`.
- `Overworld.Apps.Painting.Presentation`: the window's view model, its shelves of groups, and the lender, which other apps reference to show a painting.
- `Overworld.Apps.Painting.Desktop`: the page in `web/` and `Program.cs`.
- `Overworld.Apps.Painting.Tests` and `Overworld.Apps.Painting.Presentation.Tests`.
