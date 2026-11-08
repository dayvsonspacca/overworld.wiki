Crafter is an app for coding with AI. Each project keeps the rules its agent follows, a summary, todos and a library of skills; each chat shows what the agent said, thought, planned and did. It lives in `apps/Crafter` and talks to agents through the [[Allay]] part.

## Projects and what they keep

A project is a folder. Open projects are listed, in rail order, in `projects.json` in Crafter's [[Chest]] folder (`Projects/Shelf.cs`). The rest lives in the project, under `.crafter/`:

- `settings.json`: its name, its icon and its **axioms**, the rules the agent follows in every chat (`Projects/SettingsStore.cs`, `Axioms/AxiomBook.cs`);
- `summary.md`: the **summary**, what the project is, its stack, its layout and its commands (`Summaries/SummaryStore.cs`);
- `todos.json`: the **todos**, each with a number, done or not (`Todos/TodoList.cs`).

**Preferences** are `preferences.json` in Crafter's folder (`Preferences/UserPreferences.cs`): the projects root where the folder picker starts, the linked library and the default skills.

## The skills library

Skills live in a git repository you link with `link-library`; Crafter mirrors it into its folder (`Library/Mirror.cs`), one `skills/<id>/` folder per skill with a `skill.json` and an `instructions.md`. `sync-library` brings it up to date, `save-skill` writes one, commits it and pushes it. A project gets the default skills plus the ones given to it with `give-skill` (`Library/ProjectSkills.cs`).

## Chats and prompts

A project's chats are kept in Crafter's `chats/` folder, one file per project, with each chat's agent, title, session id and turns (`Conversations/ChatStore.cs`). A new chat takes the first hired agent and is titled by its first prompt's first line, up to 40 characters.

A prompt is built from what was typed (`Conversations/Asking.cs`). An empty message with nothing attached is refused; so is one that opens with a `/command` that is not one of the project's skills, so an agent's own commands never run from Crafter. `@path` words that name a file or folder in the project become file mentions, and `/skill` words become the skills the prompt calls:

```csharp
return new Prompt(text, [.. mentioned.Concat(attached).Distinct()], SkillCalls.In(text, skills));
```

A chat starts with the agent's mode, model and effort from the [[Allay|Allay app]], and can change them for itself. Messages sent while the agent works wait in a queue; Stop clears it.

## The workshop

`Sessions/Workshop.cs` opens a chat's session. It admits the chat to Crafter's MCP server (`Sessions/Toolbox.cs`), builds the brief with `ProjectBrief`, and begins the agent's session, resuming the chat's session id when it has one:

```csharp
var tools = toolbox.Admit(folder, ask, () => _ = KeptAsync(folder), title => chat?.Rename(title));
var brief = await briefs.OfAsync(folder, [tools], cancellationToken);
```

The brief's context is the summary, its rules the axioms and its skills the project's skills (`Sessions/ProjectBrief.cs`). The tool server, named `crafter`, serves `list-todos`, `show-library`, `list-chats`, `read-chat` and `show-picture`; [[Painting|Painting app]]'s `paint`; [[Dye|Dye app]]'s palettes and themes as `dye-list`, `dye-show`, `dye-themes-list` and `dye-themes-show` (another app's operation is served under its app's name with `Toolbox.Borrow`); `add-todo`, `complete-todo`, `remove-todo`, `edit-project`, `give-skill` and `save-skill`; `rename-chat`; and `propose-axiom`, `propose-axiom-removal` and `propose-summary`, which wait for the user to approve or decline in the chat. Each token is bound to the project's folder, so the agent never names the project, and every tool is free to use. When one of the writes succeeds, every open chat of the project is rebriefed.

## Other apps in the chat

What an act gives back can be another app's thing, and the chat shows it right under the act, drawn by that app (see [[How an app opens inside another]]). The `Timeline` reads a successful result as JSON and asks each lender in `Abilities.Lenders`, Painting's and Dye's, in turn; the first that knows the thing lends it, and a `LoanEntry` goes under the act. It works whether the agent used a Crafter tool, like `paint` or `dye-show`, or an app's own command in a terminal, like `overworld:painting paint`, as long as the result is the whole JSON. A thing with a key already in the chat is not shown again: a painting painted again by its id redraws in the frame it has.

The entry is a [[Desktop]] `ItemFrame` whose item is the loan; `WorkbenchView.axaml` lists which view draws each kind of loan. Expanding it shows the same view over the whole conversation (`LoanStage`); Esc closes it, caught on its way down from the window, before the page or the message box can take it, since in the message box Esc stops the agent.

## Bells

When the agent asks a question or a permission, the chat rings the [[Bell]] (`Bells/Ringer.cs`, `Bells/RequestBell.cs`). The notice reads like "Run a command?" or "A question", with the project and chat as context and the agent's color; it is quiet when that chat is shown and the window is active. A permission offers Deny, Allow once and, when it can be remembered, Always allow.

Crafter follows the Bell's signal and collects its notices. An answer comes back as the request's decision (`AllowOnce`, `AllowAlways`, `Deny`, `Answers`, otherwise `Skip`). Answering in the chat withdraws the notice, and so does the agent withdrawing the request; quitting withdraws them all. **Open** on a notice brings the window forward and opens that project and chat (`Workbench/Attention.cs`).

## The window

From left to right (`Desktop/Workbench/WorkbenchView.axaml`): the **rail** of projects, the project's **chats**, searchable, the **chat** as a timeline, or the project's page with its branch, summary and skills, and the **aside** with todos, skills and axioms. Preferences take the whole window but the rail. Ctrl+B and Ctrl+Alt+B hide the chats and the aside.

## The gate

Until a hired agent is ready, a gate covers the window (`Presentation/Gate/GateViewModel.cs`): "Crafter needs an agent" when nobody is hired, "Your agent can't work yet" when none is ready, with a button that opens the [[Allay|Allay app]]. It follows the `agents` signal on the [[Beacon]] and opens on its own.

## Operations

`overworld:crafter` serves these on the command line and over MCP (see [[How an operation travels]]), each taking the project's `--folder` where it needs one:

- projects: `list projects`, `add project`, `edit project`, `remove project`, `move project`;
- `list axioms`, `add axiom`, `remove axiom`; `show summary`, `write summary`;
- `list todos`, `add todo`, `complete todo`, `remove todo`;
- `show preferences`, `set projects root`;
- `show library`, `link library`, `sync library`, `save skill`, `set default skill`, `list project skills`, `give skill`.

The chat tools, the proposals and `show-picture` are only served to a chat's session. With no arguments, `overworld:crafter` opens the window.

## How the code is split

- `Overworld.Apps.Crafter`: the logic, with no UI: projects, axioms, summaries, todos, the library, chats, the workshop, the bells and the operations. It references Allay, [[Bedrock]], [[Bell]], [[Chest]] and `Overworld.Mcp`.
- `Overworld.Apps.Crafter.Presentation`: the view models, the timeline, markdown and highlighting, with no Avalonia; it knows other apps only through [[Bedrock]]'s lending.
- `Overworld.Apps.Crafter.Desktop`: `Program.cs`, which wires it all with Claude Code and the lenders, and the Avalonia views. It references the views of the apps that lend to it, `Overworld.Apps.Painting.Views` and `Overworld.Apps.Dye.Views`.

The logic and the presentation each have a tests project.
