An Overworld app can show another app's thing inside itself, alive: a painting from [[Painting|Painting app]] or a palette from [[Dye|Dye app]] right in a [[Crafter|Crafter app]] chat, drawn by the app it belongs to. This page follows one through every part.

## Why not the other app's window

On Wayland, one process can't put another's window inside its own; there is no XEmbed. So the app that owns a thing lends a **view** of it instead, and the host draws that view in its own window. The thing is the same, read from the owner's own store; the view is the owner's; the theme is the one every app wears.

## Three pieces

- **Lending**, in [[Bedrock]] (`Lending/`): an `ILoan` is a thing lent, with a `Key` that says what it is across every loan of it, the `Source` app that lends it, its `Title`, and `IsLive`, whether the host shows it now. An `ILender` knows its app's things in what an operation gave back:

  ```csharp
  public interface ILender
  {
      ILoan? Lend(JsonElement said);
  }
  ```

  Apps only share Bedrock, so the contract lives there, with nothing of a window in it.
- **The lenders**, in each app's presentation: `PaintingLender` lends paintings, `DyeLender` palettes and themes. Each app's views project draws its loans: `PaintingLoanView`, `PaletteLoanView`, `ThemeLoanView`.
- **The item frame**, in [[Desktop]] (`Framing/ItemFrame.cs`): the card a host shows a loan in, naming the app that lends it, with the thing's title, an expand button and the lent view below.

## Following one palette

1. An agent in a Crafter chat calls `dye-show` with `Sea`. Crafter's tool server serves Dye's `show` operation under that name (`Toolbox.Borrow`), so it runs Dye's own code and gives back Dye's own JSON:

   ```json
   { "name": "Sea", "colors": ["#003F5C", "#2F4B7C", "#58508D", "#BC5090", "#FFA600"] }
   ```

   Running `overworld:dye show --name Sea` in a terminal gives back the same, and works the same from here on.
2. The act's result reaches the chat's `Timeline`, which reads it as JSON once and asks each lender in turn. Painting's doesn't know it; Dye's does, and lends a `PaletteLoan` keyed `dye:palette:Sea`.
3. The timeline puts a `LoanEntry` right under the act. If a loan with that key is already in the chat, it puts nothing, so a thing is shown once however often it comes back; a painting painted again by its id redraws in the frame it already has.
4. The chat's view shows the entry in an `ItemFrame` with `Dye` and `Sea · 5 colors` in its header. Inside, a `ContentControl` shows the loan, and the `DataTemplates` Crafter's window lists pick the lending app's view for it: `PaletteLoanView`, a band per colour with its hex.
5. Expanding the frame shows the same view over the whole conversation until Esc (`LoanStage`).

## Alive, but only while seen

A painting is a live web page, and each one costs a WebKit process of its own, about 60 MB. So the item frame keeps the lent view only while it is seen:

- placed in sight, it comes alive at once; scrolled into sight, it waits for the scrolling to pause, so frames only flicked past never do;
- out of sight for a second, or hidden with what holds it (a chat put aside), it lets the view go;
- it tells the loan through `IsLive`, so a painting follows the `painting` signal only while seen.

With 30 paintings in a column, that is about 500 MB and 4 processes at rest instead of 2.2 GB and 31, and scrolling past them no longer stalls. The wheel over a frame scrolls what holds it rather than the page inside; the page scrolls expanded.

## Lending something new

For an app to lend a thing:

1. Give its operation a result that says what it is, and write a lender in the app's presentation that knows that shape and lends a loan with a key of its own, like `dye:theme:<name>`.
2. Draw the loan in the app's views project.
3. In the host, add the lender to its list and a `DataTemplate` from the loan to its view.

The host's timeline doesn't change.
