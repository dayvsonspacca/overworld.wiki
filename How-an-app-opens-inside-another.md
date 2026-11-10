An Overworld app can show another app's thing inside itself, alive: a painting from [[Painting|Painting app]] or a palette from [[Dye|Dye app]] right in a [[Crafter|Crafter app]] chat, read from the app it belongs to and kept up to date by it. This page follows one through every part.

## Why not the other app's window

On Wayland, one process can't put another's window inside its own; there is no XEmbed. So the app that owns a thing **lends** it instead: it says what the thing is and how to read it again, and the host draws it in its own page. The thing is the same, read from the owner's own store; the theme is the one every app wears.

## Three pieces

- **Lending**, in [[Bedrock]] (`Lending/`): an `ILoan` is a thing lent, with a `Key` that says what it is across every loan of it, the `Source` app that lends it, its `Title`, and `IsLive`, whether the host shows it now. An `ILender` knows its app's things in what an operation gave back:

  ```csharp
  public interface ILender
  {
      ILoan? Lend(JsonElement said);
  }
  ```

  Apps only share Bedrock, so the contract lives there, with nothing of a window in it.
- **The lenders**, in each app's presentation: `PaintingLender` lends paintings, `DyeLender` palettes and themes. A loan is a view model like any other, so the [[Web]] mirror sends it to the host's page with its properties and commands.
- **The drawing**, in the page: the kit's `ItemFrame` is the card a loan is shown in, naming the app that lends it, with the thing's title, its actions and an expand button; `LoanView` in `@overworld/chat` draws what is inside it by the loan's type: a painting in an `iframe`, a palette as bands, a theme as its roles.

## Following one palette

1. An agent in a Crafter chat calls `dye-show` with `Sea`. Crafter's tool server serves Dye's `show` operation under that name (`Toolbox.Borrow`), so it runs Dye's own code and gives back Dye's own JSON:

   ```json
   { "name": "Sea", "colors": ["#003F5C", "#2F4B7C", "#58508D", "#BC5090", "#FFA600"] }
   ```

   Running `overworld:dye show --name Sea` in a terminal gives back the same, and works the same from here on.
2. The act's result reaches the chat's `Timeline` (in `Overworld.Allay.Presentation`), which reads it as JSON once and asks each lender in turn. Painting's doesn't know it; Dye's does, and lends a `PaletteLoan` keyed `dye:palette:Sea`.
3. The timeline puts a `LoanEntry` right under the act. If a loan with that key is already in the chat, it puts nothing, so a thing is shown once however often it comes back.
4. The mirror sends the entry and its loan to the page. The chat's message list draws the entry in an `ItemFrame` with `Dye` and `Sea · 5 colors` in its bar; inside, `LoanView` sees a `PaletteLoan` and draws a band per colour with its hex.
5. Expanding the frame shows the same thing over the whole conversation until Esc.

A painting goes the same way, with one more thing: its key names its version, `painting:<id>:<version>`, so each version the agent paints gets a frame of its own, and the frame steps through the others with the loan's previous and next commands.

## Alive, but only while seen

A painting is a live page, and a chat can hold many. So the item frame keeps what it lends only while it is seen:

- scrolled into sight, it waits for the scrolling to pause, 150 ms, so frames only flicked past never wake;
- out of sight for a second, it lets the page go and shows that it sleeps;
- it tells the loan through `IsLive`, set from the page, so a painting reads its version and follows the `painting` signal only while seen.

## Lending something new

For an app to lend a thing:

1. Give its operation a result that says what it is, and write a lender in the app's presentation that knows that shape and lends a loan with a key of its own, like `dye:theme:<name>`.
2. Teach `LoanView` (`src/Overworld.Web/Chat/src/messages.tsx`) to draw the loan's type.
3. In the host, add the lender to its list: Crafter's `Abilities.Lenders`, or the lenders a `ChatViewModel` is given, as Dye and Painting give theirs.

The host's timeline doesn't change.
