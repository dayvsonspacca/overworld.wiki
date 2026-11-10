Crafter is an app for coding with AI. Each project keeps the rules its agent follows, a summary, todos and a library of skills; each chat reads as one thread of what the agent said, thought, planned and did. The agent keeps working when Crafter is closed, in Allay's service. Crafter opens on a home of its own, with every project at a glance and an agent of its own for making projects. It lives in `apps/Crafter` and talks to agents through the [[Allay]] part.

## Projects and what they keep

A project is a folder. Open projects are listed, in rail order, in `projects.json` in Crafter's [[Chest]] folder (`Projects/Shelf.cs`). The rest lives in the project, under `.crafter/`:

- `settings.json`: its name, its icon and its **axioms**, the rules the agent follows in every chat (`Projects/SettingsStore.cs`, `Axioms/AxiomBook.cs`);
- `summary.md`: the **summary**, what the project is, its stack, its layout and its commands (`Summaries/SummaryStore.cs`);
- `todos.json`: the **todos**, each with a number, done or not (`Todos/TodoList.cs`).

**Preferences** are `preferences.json` in Crafter's folder (`Preferences/UserPreferences.cs`): the projects root where the folder picker starts, the linked library and the default skills.

## The skills library

Skills live in a git repository you link with `link-library`; Crafter mirrors it into its folder (`Library/Mirror.cs`), one `skills/<id>/` folder per skill with a `skill.json` and an `instructions.md`. `sync-library` brings it up to date, `save-skill` writes one, commits it and pushes it. A project gets the default skills plus the ones given to it with `give-skill` (`Library/ProjectSkills.cs`).

## Chats and prompts

A project's chats are kept in Crafter's `chats/` folder, one file per project, with each chat's agent, title, session id and turns (`Conversations/ChatStore.cs`). A new chat takes the first hired agent and is titled by its first prompt's first line, up to 40 characters. Each time a chat is kept, the store stamps when, as `touched`, so the home can list the chats talked in last; a chat kept before that has none until it is talked in again.

A prompt is built from what was typed (`Conversations/Asking.cs`). An empty message with nothing attached is refused; so is one that opens with a `/command` that is not one of the project's skills, so an agent's own commands never run from Crafter. `@path` words that name a file or folder in the project become file mentions, and `/skill` words become the skills the prompt calls:

```csharp
return new Prompt(text, [.. mentioned.Concat(attached).Distinct()], SkillCalls.In(text, skills));
```

A chat starts with the agent's mode, model and effort from the [[Allay|Allay app]], and can change them for itself. Messages sent while the agent works wait in a queue; Stop clears it. In the message box Esc stops the agent; stopped before it said anything, the message comes back to the box. Esc twice clears it.

## The workshop

`Sessions/Workshop.cs` opens a chat's session. It admits the chat to Crafter's tools (`Sessions/Toolbox.cs`), builds the brief with `ProjectBrief`, and opens the chat in Allay's service as a **kept** chat, resuming its session id when it has one and handing over the command that brings it back:

```csharp
var opened = await link.OpenAsync(record.Id.Value.ToString(), record.Agent.Value, brief, record.SessionId, record.Turns, keep: true, cancellationToken, opener?.Invoke(folder, record.Id));
```

The service saves the chat as the agent goes, so closing Crafter only leaves it: the agent goes on, and a reply that finished meanwhile shows up when the chat is opened again; Crafter adds what it missed and keeps it in its own `chats/` (see [[How a chat works]]). When the service isn't running, the workshop begins the session inside Crafter, as before.

The brief's context is the summary, its rules the axioms and its skills the project's skills (`Sessions/ProjectBrief.cs`). It gives the agent two tool servers:

- **`crafter`**, by command: `crafter tools <folder>` (`Toolbox.ServeAsync`), which the agent starts itself over stdio, so these work with Crafter closed. It serves `list-todos`, `show-library`, `list-chats`, `read-chat` and `show-picture`; [[Painting|Painting app]]'s `paint`, `painting-list`, `painting-show`, `painting-restore` and `painting-group`; [[Dye|Dye app]]'s palettes and themes as `dye-list`, `dye-show`, `dye-themes-list` and `dye-themes-show` (another app's operation is served under its app's name with `Toolbox.Borrow`); and `add-todo`, `complete-todo`, `remove-todo`, `edit-project`, `give-skill` and `save-skill`. The folder is preset in every tool, so the agent never names the project, and every tool is free to use. When one of the writes succeeds, it lights the `crafter` signal, and an open Crafter follows it and rebriefs its open chats.
- **`crafter-chat`**, by address, on the window's own `McpHttpHost`: `rename-chat`, and `propose-axiom`, `propose-axiom-removal` and `propose-summary`, which wait for the user to approve or decline in the chat. These need the window, so they are the only tools that stop when Crafter closes.

## Other apps in the chat

What an act gives back can be another app's thing, and the chat shows it right under the act (see [[How an app opens inside another]]). The `Timeline` reads a successful result as JSON and asks each lender in `Abilities.Lenders`, Painting's and Dye's, in turn; the first that knows the thing lends it, and a `LoanEntry` goes under the act. It works whether the agent used a Crafter tool, like `paint` or `dye-show`, or an app's own command in a terminal, like `overworld:painting paint`, as long as the result is the whole JSON. A thing with a key already in the chat is not shown again.

A painting is pinned to the version the agent painted: painting it again by its id shows a new frame for the new version, and each frame steps through the others with its previous and next buttons. The page draws the entry in the kit's `ItemFrame`; expanding it shows the same thing over the whole conversation, and Esc closes it.

## Bells

When the agent asks a question or a permission while Crafter is open, the chat rings the [[Bell]] from `crafter`, with [[Allay]]'s `Ringer` and `RequestBell`. The notice reads like "Run a command?" or "A question", with the project and chat as context and the agent's colour; it is quiet when that chat is shown and the window is active. A permission offers Deny, Allow once and, when it can be remembered, Always allow. An answer comes back as the request's decision; answering in the chat withdraws the notice, and so does the agent withdrawing the request. **Open** brings the window forward and opens that project and chat (`Workbench/Attention.cs`).

Closing Crafter withdraws what it rang and leaves its chats to the service. From then on, a request in one of them rings from `allay`, and **Open** runs the opener Crafter gave, `crafter summon <folder> <chat>`, which opens Crafter on that chat.

## One window

Crafter keeps a single window (`Desktop/Summoning/Presence.cs`). The first `crafter` takes a lock file next to Overworld's sockets. Another one, like `crafter summon` from a notice, finds it taken: it leaves where to go in a summons file, lights `crafter-summon` on the [[Beacon]] and quits; the open window takes the summons and opens that chat, or just comes forward. Under `just dev` the names become `crafter-dev`, so a Crafter from the sources runs beside the installed one.

## The home

Crafter opens on its home, not inside a project: the home is simply no project chosen (`Workbench/WorkbenchViewModel.ShowsHome`). The house on top of the rail, or Ctrl+H, goes back to it; removing a project goes there too, and a summons from the [[Bell]] still opens straight on its chat.

Opening the home **surveys** every project (`Home/HomeViewModel.SurveyAsync`, `ProjectViewModel.SurveyAsync`): its branch, its chats and its todos, without opening any chat's session. The page draws:

- the **projects** as cards: icon, name, folder and branch, the last line said, and pills for the agents working, a chat **waiting on you**, the chats and the todos left. A click opens the project; the + on a card starts a chat in it;
- **Add a project** and **Preferences**, the same modal and page as from the rail;
- the **recent chats**, the six last touched across every project, newest first, each with how long ago; a click opens it in its project (`Home/RecentChatViewModel`).

The pills follow the chats as they go: each chat summary tells the project when it starts working, is answered or waits, and the project tells the home. A chat waits on you while a question, a permission or a proposal is open in it (`ConversationViewModel.IsWaiting`), and stops when it is answered or the agent's reply ends.

## The home's chat

The home has a chat in a bubble, like [[Dye|Dye app]]'s: the Allay in the corner, opened with a click or Ctrl+J, for asking an agent to start a project, clone one or tidy them up. It is a disposable chat (a `ChatViewModel` over a `Lobby`, see [[How a chat works]]), never saved, that ends when Crafter closes.

Its brief (`Sessions/HomeBrief.cs`) sets it in the projects root from the preferences, says what Crafter is and how to make a project there, its folder scaffolded, cloned or `git init`ed and then added with `add-project`, and hands it `crafter mcp`, every Crafter operation (`AppHost`). The reads are free; a write, like `add-project`, `edit-project` or `remove-project`, asks first. When the agent is done answering, the workbench lists the projects again (`WorkbenchViewModel.RelistAsync`), keeping the ones already shown, so what it added, renamed or removed is on the rail at once.

Work inside a project belongs to that project's own chats, so the home's agent hands it over with **`open-chat`**: a project's folder and, if it has one, the prompt. Crafter goes to the project, as Ctrl+1…9 or the rail would, opens a new chat there and sends the prompt as its first message; from there it is a project chat like any other, kept in Allay's service and briefed with the project, and its agent knows nothing of the home's chat, so the prompt says the whole task. A folder that is not a project open in Crafter is refused with `project.not_open`; a project added in the same answer is found, since the workbench lists the projects again before it gives up.

`open-chat` lives on the window, not in `crafter mcp`: it moves the window and needs an answer (the chat opened, or why not), and `crafter mcp` is a process of its own that only reaches the window through the [[Beacon]], whose signals carry no reply. The window lends it to the home's brief as **`crafter-home`**, by address on its own `McpHttpHost` (`Toolbox.Lend`), and runs it on the page's loop (`OpenChatOp` → `WorkbenchViewModel.OpenChatAsync`), through the same path as the + on a card: `ProjectViewModel.FreshChatAsync`, then the conversation's own send, waiting for the chat's desk so it starts with the agent's mode, model and effort. Like the other writes, it asks first.

Inside a project, Ctrl+J still opens the chat's background jobs; the bubble lives only on the home.

## The window

From left to right (`web/src/main.tsx`): the **rail**, with the home on top and the projects under it, the project's **chats**, searchable, the **chat** as one thread, or the project's page with its branch, summary and skills, and the **trail**: a slim strip of buttons for todos, axioms, skills and the chat's background jobs, each with its count, that opens a drawer beside the chat. Preferences take the whole window but the rail.

The chat reads as one thread (`@overworld/chat`'s message list): each reply hangs on a line in the agent's colour, its acts said in a sentence like "Read Program.cs · Edited Toolbox.cs", which opens to show each one. Only the latest entries are drawn at first; scrolling up brings back what was said before. The message box, with its mentions, pictures and queue, and the proposal cards are Crafter's own, plugged into the shared list (`web/src/chat/`).

Ctrl+B hides the chats, Ctrl+Alt+B opens or closes the drawer and Ctrl+J opens the background jobs; Ctrl+T starts a chat, Ctrl+Tab moves between chats, Ctrl+H goes home, Ctrl+1 to Ctrl+9 go to a project, and Ctrl+Shift+P lists them all.

## The gate

Until a hired agent is ready, a gate covers the window (`Presentation/Gate/GateViewModel.cs`): "Crafter needs an agent" when nobody is hired, "Your agent can't work yet" when none is ready, with a button that opens the [[Allay|Allay app]]. It follows the `agents` signal on the [[Beacon]] and opens on its own.

## Operations

`overworld:crafter` serves these on the command line and over MCP (see [[How an operation travels]]), each taking the project's `--folder` where it needs one:

- projects: `list projects`, `add project`, `edit project`, `remove project`, `move project`;
- `list axioms`, `add axiom`, `remove axiom`; `show summary`, `write summary`;
- `list todos`, `add todo`, `complete todo`, `remove todo`;
- `show preferences`, `set projects root`;
- `show library`, `link library`, `sync library`, `save skill`, `set default skill`, `list project skills`, `give skill`.

The chat tools, the painting and Dye tools, the proposals and `show-picture` are only served to a chat's session, and `open-chat` only to the home's chat. With no arguments, `overworld:crafter` opens the window; `overworld:crafter mcp` serves the operations above over stdio, as the home's chat uses them; `overworld:crafter tools <folder>` serves a project's shared tools over stdio, and `overworld:crafter summon <folder> <chat>` opens a chat in the window, opening it if needed.

## How the code is split

- `Overworld.Apps.Crafter`: the logic, with no UI: projects, axioms, summaries, todos, the library, chats, the workshop, the toolbox and the operations. It references [[Allay]], [[Bedrock]], [[Bell]], [[Chest]] and `Overworld.Mcp`.
- `Overworld.Apps.Crafter.Presentation`: the view models, the home's among them, and highlighting; the timeline and Markdown come from `Overworld.Allay.Presentation`, and other apps only through [[Bedrock]]'s lending.
- `Overworld.Apps.Crafter.Desktop`: `Program.cs`, which wires it all with Claude Code and the lenders; `Summoning/Presence.cs`; and the page in `web/`, on the [[Web]] kit and `@overworld/chat`. It references the presentation of the apps that lend to it, `Overworld.Apps.Painting.Presentation` and `Overworld.Apps.Dye.Presentation`.

The logic and the presentation each have a tests project.
