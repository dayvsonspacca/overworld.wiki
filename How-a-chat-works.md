An agent's chat in Overworld doesn't live in the app that shows it. It lives in [[Allay]]'s service, a process of its own that the [[Daemon]] keeps running; an app opens a chat there and watches it. [[Crafter|Crafter app]] keeps its chats; [[Dye|Dye app]] and [[Painting|Painting app]] open one that lasts while they are open. This page follows a chat from the app to the agent and back.

## Why a service

A chat used to live inside Crafter, so closing the window cut the agent off mid-reply, and no other app could hold a chat. Now the service holds every chat: an app can close and the agent goes on, any app can open a chat with a few lines, and a question the agent asks while nobody looks still reaches you, through the [[Bell]].

## The service

`overworld:allay serve` (`apps/Allay/Overworld.Apps.Allay.Desktop/AllayService.cs`) runs an `AllayHost` on `$XDG_RUNTIME_DIR/overworld-allay.sock`. It has the same crew as every app, over Allay's `agents.json`, so it begins sessions with the agent you hired. If another service already answers on the socket it exits with 3; SIGTERM or Ctrl+C stop it, saving every kept chat and ending every session first. The daemon starts it with the session and restarts it if it stops (`Spawner/AllaySupervisor.cs`).

## Talking to it

An app talks to the service through an `AllayLink` (`src/Overworld.Allay/Remote/AllayLink.cs`), one connection per app. What goes over it is an `Envelope`, one JSON line each way (`Envelope.cs`, `Wire.cs`), named by an op from `Op.cs`:

| From the app | What it does |
|---|---|
| `open` | opens a chat with an agent, a brief, the session to resume, the turns so far, whether to keep it and the command that brings it back |
| `ask`, `cancel`, `withdraw` | sends a prompt with its setup, stops the reply, takes a prompt back |
| `decide` | answers a permission or questions |
| `rebrief` | gives the session a new brief |
| `stop`, `output` | stops a background job, reads its output |
| `leave`, `end` | stops watching the chat, or ends it |

Back come `opened`, then `heard` with each moment as it comes, `known` with the session's id once a reply is done, `jobs` when the background jobs change, and `answer`.

`OpenAsync` gives back a `RemoteSession`, an `ISession` like Claude Code's own, so a `Conversation` works the same over the socket as in the app. When nothing answers on the socket, it fails with `allay.unreachable`; then Crafter's `Workshop` and the `Lobby` begin the agent's session inside the app instead, as before the service. If the service goes away mid-reply, the reply ends with "Allay stopped answering. Open the chat again once it is back."

## Watching and leaving

The service keeps a `HostedChat` for each chat (`Remote/HostedChat.cs`), with the session and the conversation. Every app that opens it watches it and hears every moment. Opening a chat that is already open joins it: the app gets the turns so far, the reply in progress with the moments heard of it, and the jobs, so a window opened mid-reply picks it up where it is.

When an app leaves, by closing or with `leave`, the agent goes on. `end` ends the session.

## Kept and disposable chats

Each chat is opened with `keep`.

**Kept** chats, like Crafter's, are saved by the service in `chats/<chat>.json` under Allay's [[Chest]] folder (`Remote/Transcripts.cs`): the session's id, the turns, and the moments of a reply still going. It saves a second after the last moment and again when a reply ends. When the chat is opened again, the service reads it back and resumes the agent's session. A reply that the service's own stopping cut short comes back as a reply ended by `Failed`, "Allay stopped before this reply finished." (`Remote/Transcript.cs`).

Crafter catches up when it opens one of its chats: if the service has turns Crafter hasn't kept, it adds them to the timeline and keeps them in its own `chats/` (`ConversationViewModel.CatchUpAsync`). So a reply that finished while Crafter was closed is there when you come back.

**Disposable** chats, `keep` false, are never saved. When the last app watching one leaves, it ends. Dye's, Painting's and the one on Crafter's home are disposable; they open theirs through a `Lobby` (`src/Overworld.Allay/Visits`), which takes the first hired agent and its setup, opens the chat in the service with a fresh id, or right in the app when the service isn't there, and gives back a `Visit`: the agent's name and colour, the setup and the conversation. Their chat ends when the app closes.

## Tools by command

An agent reaches an app through the app's own operations, as MCP tools. A `ToolServer` in the brief can be an address, an HTTP endpoint with a token served by an open window (`McpHttpHost`), or a **command** the agent starts itself and talks to over stdio:

```csharp
ToolServer.Started(name, command, arguments, freeTools, patience)
```

Claude Code gets it as a `stdio` entry in its `--mcp-config` (`Cli/McpConfig.cs`). Tools started by command don't need the app's window, so they keep working in a chat whose app is closed.

- **Dye and Painting** hand their chat `overworld:dye mcp` and `overworld:painting mcp`, which serve every operation of the app (`AppHost`); **Crafter's home** hands its chat `crafter mcp` the same way, with no folder preset, so the agent names the project it works on.
- **Crafter** hands each chat `crafter tools <folder>` (`Toolbox.ServeAsync`), an `McpHost` with the project's folder preset in every tool and the instructions for using them; a write that succeeds lights the `crafter` signal, so an open Crafter rebriefs its chats. Only `rename-chat` and the proposals stay on `crafter-chat`, the window's HTTP server, because they need the window.

A server's free tools go to `--allowedTools`, as `mcp__<server>__<tool>`; any other tool asks first. Dye, Painting and Crafter's home free their reads, like `list` and `show`, so the agent asks before it writes; a Crafter project's chat frees all of its own.

## The Bell

A permission or a question rings the [[Bell]] through [[Allay]]'s `Bells/` (`RequestBell`, `Ringer`, `Ringing`), from one of two places:

- **The app, while it watches.** Crafter's chats ring from `crafter`, Dye's and Painting's from `dye` and `painting`. The notice is quiet, kept in the control center without a toast, when the chat is open in the active window. **Open** brings the window and the chat forward.
- **The service, while nobody watches.** When the last app leaves a chat, the service rings every request still open in it, and any that comes later, from `allay`, with the project's folder name as context and the agent's colour. An answer becomes the decision. **Open** runs the opener the app gave at `open` (`Remote/Launcher.cs`): Crafter gives `crafter summon <folder> <chat>`, which brings Crafter up on that chat. When an app watches the chat again, the service withdraws its notices.

Either way, a request answered or withdrawn takes its notice away.

## One Crafter

For Open to land somewhere, Crafter keeps a single window (`apps/Crafter/Overworld.Apps.Crafter.Desktop/Summoning/Presence.cs`). The first `crafter` holds a lock file; another one, like `crafter summon`, finds it held, leaves its summons in a file, lights `crafter-summon` on the [[Beacon]] and quits. The open window takes the summons and opens that chat, or just comes forward.

## The shared pieces

What draws a chat is shared, so any app can have one.

In C#, `src/Overworld.Allay.Presentation`:

- `Conversations/Timeline.cs` turns turns and moments into entries: `PromptEntry`, `SpeechEntry`, `ThoughtEntry`, `ActEntry`, `PlanEntry`, `PermissionEntry`, `QuestionsEntry`, `NoticeEntry`, `OutcomeEntry`, `PictureEntry` and `LoanEntry`. It shows the latest 15 and brings back earlier ones as you scroll up, and asks the app's lenders about what an act gave back (see [[How an app opens inside another]]).
- `Pulse` says the agent is "Thinking…", "Writing…" or "Working…", and for how long.
- `Hidden.Properties` lists what the [[Web]] mirror must not send, like the whole list of entries behind the ones shown; each app passes it to `Mirror.Ignore`.
- `Markdown/` reads a reply into blocks.
- `Chats/ChatViewModel.cs` is a whole disposable chat over a `Lobby`: the draft, the suggestions shown in an empty chat, send, stop and restart, open and close, a loan spread over the chat, and its own bell, quiet while `IsAttended` and open.

On the page, the `@overworld/chat` package (`src/Overworld.Web/Chat`):

- `MessageList`, the thread: each reply hangs on a line in the agent's colour, with its acts said in a sentence, like "Read Program.cs · Edited Toolbox.cs", that opens to show each one;
- `PermissionCard` and `QuestionsCard`, to answer in the chat;
- `Markdown` and `StreamingMarkdown`, with code blocks shown whole, highlighted with `lowlight` in the theme's `hljs` colours, that copy with one click;
- `LoanView` and the item frames for what apps lend, a painting with its previous and next versions;
- `ChatCards`, where an app plugs in cards for entries of its own, as Crafter does for its proposals;
- `ChatBubble`, the chat in a corner.

## A chat in a bubble

Dye and Painting put a `ChatViewModel` on their root view model and draw it with `ChatBubble`; Crafter puts one on its home (`HomeViewModel.Chat`) and draws it only there. The Allay sits in the window's corner in the agent's colour, sparkling while it works; a click or Ctrl+J opens the chat over the window, and Esc closes a spread loan, then the chat. Each app briefs it with its own `Brief` (`apps/Dye/Overworld.Apps.Dye/Agents/DyeBrief.cs`, `apps/Painting/Overworld.Apps.Painting/Agents/PaintingBrief.cs`, `apps/Crafter/Overworld.Apps.Crafter/Sessions/HomeBrief.cs`): what the app is, that the chat ends when the app closes, how to use its tools, and a few suggestions to start with.

The whole of it, in Dye's `Program.cs`:

```csharp
var link = new AllayLink();
var brief = DyeBrief.Of(folder, Environment.ProcessPath ?? app.Command);
var ringer = new Ringer(new BellClient(new RedstoneClient(SocketPath.Resolve())), app.Name);
var chat = new ChatViewModel(new Lobby(crew, link), _ => Task.FromResult(brief), [new DyeLender()], DyeBrief.Suggestions, ringer, "Dye");
page.Activated += (_, _) => chat.IsAttended = true;
page.Deactivated += (_, _) => chat.IsAttended = false;
chat.Summoned += (_, _) => page.Summon();
```

When the process exits, it ends the chat, and the service lets it go.
