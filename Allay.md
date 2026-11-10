Allay is how Overworld talks to coding agents. `src/Overworld.Allay` says what an agent, a session and a conversation are, in Overworld's own words, and holds the service where every chat lives; `src/Overworld.Allay.ClaudeCode` makes Claude Code speak them; `src/Overworld.Allay.Presentation` is the chat any app can show. [[Crafter|Crafter app]], [[Dye|Dye app]] and [[Painting|Painting app]] code against the first and name Claude Code only where they start up; the [[Allay|Allay app]] is where agents are hired, and its program is the service too. [[How a chat works]] follows one chat through all of it.

## A conversation

A conversation is a list of **turns** (`Conversations/Turn.cs`): a `Prompt` the user sends, then a `Reply`. A prompt is text, attachments (a `Picture` or a `FileMention`) and the ids of the skills it calls. A reply is the **moments** the agent lived through and exactly one **outcome**:

```csharp
public sealed record Reply(IReadOnlyList<Moment> Moments, Outcome Outcome) : Turn
```

The moments (`Conversations/Moment.cs`) are:

- `Speech` and `Thought`: what it says and what it thinks, streamed in pieces;
- `Plan`: its steps, each `Pending`, `Doing` or `Done`; a new plan replaces the old one;
- `Act` and `ActResult`: something it does (a command, a read, a change, a search, a page, a delegation, a served tool…) and, under the same id, how it went;
- `Notice`: news about the session, like the model or a summarized context;
- requests: a `Permission` to act or `Questions` for the user, and `Withdrawn` when the agent takes one back.

The outcome is `Finished`, `Stopped`, `CutShort`, `Refused` or `Failed`. `ReplyRules.Broken` checks the shape: one outcome, last, and every result after its act.

A request is answered with a **decision** handed back to the session (`Conversations/Decision.cs`): `AllowOnce`, `AllowAlways`, `Deny`, `Answers` or `Skip`.

`Conversation` (`Conversations/Conversation.cs`) wraps a session and keeps the turns: it joins streamed speech and thought, keeps the latest plan, cuts results to 4000 characters, and records a `Failed` if the agent goes silent.

## Agents and sessions

An agent is an `IAgent` (`Agents/IAgent.cs`): an id, a name, a summary, a **color** the apps paint it with, the models it offers, a readiness check and `Begin`, which opens a session. Readiness is `Ready` or `Blocked`, and a blocked agent may name a remedy to run.

A session (`Agents/ISession.cs`) replies to prompts with moments, takes decisions, runs background jobs, and can wake on its own (`Woke`) when a job brings news. An agent may also be `IKeepsHistory`, to replay past sessions, and `IMetered`, to tell its usage.

## The brief

An app hands a session a `Brief` once, when it begins (`Briefs/Brief.cs`):

```csharp
public sealed record Brief(
    string Folder,
    string? Context,
    IReadOnlyList<string> Rules,
    IReadOnlyList<Skill> Skills,
    IReadOnlyList<ToolServer> Tools)
```

A skill points at its instructions file. A `ToolServer` (`Briefs/ToolServer.cs`) is an MCP server the agent may use, with the tools free to use, which never ask, and how long to wait. It is reached one of two ways:

- **by address**: an HTTP endpoint and a token, like the one an open Crafter window serves (`McpHttpHost`, see [[How an operation travels]]);
- **by command**: `ToolServer.Started(name, command, arguments, free)`, a program the agent starts itself and talks to over stdio, like `overworld:dye mcp`. Such tools work whether the app's window is open or not.

```csharp
public static Brief Of(string folder, string command) =>
    new(folder, Context, [], [], [ToolServer.Started(Tools, command, ["mcp"], Free)]);
```

That is Dye's brief (`apps/Dye/Overworld.Apps.Dye/Agents/DyeBrief.cs`). When something changes, the app calls `Rebrief` with the new brief; `Brief.Since` turns it into a `BriefChange` (rules and skills added and removed, a new context, tools changed), so the agent is told only the difference.

## Hiring

`Hiring/Crew.cs` holds the roster and the staff file, `agents.json` in Allay's [[Chest]] folder (`DataDirectory.For("allay")`). It records which agents are hired and each one's `Setup`: a `Mode` (`Auto`, `Edits`, `Plan`), a model (none means the agent's default) and an `Effort` (`Default`, `Max`). Only a ready agent can be hired. Hiring and configuring light the `agents` signal on the [[Beacon]], so every app follows.

The operations are `agents-list`, `agents-check`, `agents-hire`, `agents-configure` and `agents-usage`; the [[Allay|Allay app]] serves them.

## Metering

`Metering/Usage.cs` is a list of `Limit`s (a name, a percent used, when it resets, whether it is close) and an optional `Spending` (a name, what was spent, the currency and a cap). `Crew.UsageAsync` asks an `IMetered` agent, and answers `agent.unmetered` for the others.

## The service

A chat doesn't live in the app that shows it. `overworld:allay serve` runs Allay's service (`apps/Allay/Overworld.Apps.Allay.Desktop/AllayService.cs`), which the [[Daemon]] starts and keeps running. It listens on `$XDG_RUNTIME_DIR/overworld-allay.sock` (`Remote/AllaySocket.cs`) and holds every chat any app opens, so an agent goes on when its window closes.

`Remote/` holds both sides:

- **`AllayHost`**, in the service: accepts apps on the socket and keeps a `HostedChat` for each chat, with its session and its conversation. A second service finds the socket answering and stops with exit code 3.
- **`AllayLink`**, in an app: one connection to the service. `OpenAsync` opens a chat, or joins it if it is open, and gives back a **`RemoteSession`**, an `ISession` like any agent's, so a `Conversation` works the same over the socket.
- **`Envelope`** and **`Wire`**: what goes over the socket, one JSON line each way, named by an op from `Op.cs`: `open`, `ask`, `cancel`, `withdraw`, `decide`, `rebrief`, `stop`, `output`, `leave` and `end` from the app; `opened`, `heard`, `known`, `jobs` and `answer` back.
- **`Transcripts`**: the chats the service keeps, one file each under `chats/` in Allay's [[Chest]] folder.
- **`Launcher`**: runs the command an app gave to bring its chat back, when its notice is opened.

A chat is **kept** or **disposable**. A kept chat, like each of Crafter's, is saved by the service as it goes and caught up on when the app opens it again; a disposable one, like the chat in Dye, Painting or on Crafter's home, is never saved and ends when its app leaves. While no app watches a chat, a request in it rings the [[Bell]] from `allay`. When the service isn't running, an app begins the agent's session inside itself, as before. See [[How a chat works]].

## Visits

`Visits/` opens a disposable chat for an app that doesn't keep its chats. `Lobby` takes the first hired agent and its setup, and opens a session with a brief: through the service when it answers, with a fresh chat id and `keep` false, or right in the app otherwise. A `Visit` is what it gives back: the agent's name and colour, the setup and the conversation.

## Bells

An agent's request becomes a [[Bell]] notice through `Bells/` (`RequestBell`, `Ringer`, `Ringing`), shared by every app that holds a chat and by the service:

- `RequestBell.Ring` turns a `Permission` into buttons titled like "Run a command?", with its subject, **Deny**, **Always allow** when it can be remembered, and **Allow once**; and `Questions` into questions titled "A question". `RequestBell.Decision` turns the reply back into a decision.
- `Ringer` rings and withdraws a sender's notices, follows the `bell` signal and collects what was answered or opened.
- `Ringing` says where the request comes from (its context and colour), whether to ring it quietly, what to do with the decision and how to open it.

## The chat any app can show

`src/Overworld.Allay.Presentation` draws a chat on the C# side, with no window in it:

- `Conversations/`: the `Timeline`, which turns turns and moments into entries (a prompt, speech, a thought, an act, a plan, a permission, questions, a notice, an outcome, a picture, a loan), shows the latest of them and the earlier ones as you scroll up, and asks the app's lenders about what an act gave back; `Pulse`, which says the agent is thinking, writing or working, and for how long; and `Hidden`, the properties the [[Web]] mirror must not send.
- `Markdown/`: a reply's text, read into blocks with Markdig.
- `Chats/ChatViewModel`: a whole disposable chat over a `Lobby`, with its draft, suggestions, stop and restart, ready to be put in a corner of any window.

Its page side is the `@overworld/chat` package. See [[How a chat works]].

## Claude Code

`ClaudeCode` (`src/Overworld.Allay.ClaudeCode/ClaudeCode.cs`) is the agent `claude-code`, colored `#D97757`. It is ready when `claude --version` answers a version and `claude auth status --json` says it is signed in; otherwise it is blocked with the install or sign-in command.

### A session

A session runs `claude -p` with stream-json in and out (`Cli/Options.cs`), the permission prompt on stdio and the mode as `--permission-mode` (`auto`, `acceptEdits`, `plan`), plus `--model`, `--effort` and `--resume` when they apply. `Session.cs` adds the brief: the system prompt via `--append-system-prompt` (written by `Cli/BriefText.cs`), the tool servers via `--mcp-config` (`Cli/McpConfig.cs`, an `http` entry for an address, a `stdio` one for a command), their free tools via `--allowedTools` as `mcp__<server>__<tool>`, and the skills copied to a shelf under `claude-code/skills` reached with `--add-dir`. Slash commands are off, and `Cli/Launcher.cs` turns off CLAUDE.md files and memory, so the brief is all it is told. A rebrief goes in front of the next prompt as a `<brief-update>`.

### From the stream to moments

`Protocol/Transcript.cs` reads each line and makes moments:

| Claude Code says | Overworld hears |
|---|---|
| `system` / `init` | `Notice` with the model |
| `system` / `compact_boundary` | `Notice` that the context was summarized |
| `stream_event` text and thinking deltas | `Speech`, `Thought` |
| `assistant` `tool_use` | `Act`; `TodoWrite` becomes a `Plan` |
| `user` `tool_result` | `ActResult` |
| `control_request` `can_use_tool` | `Permission`, or `Questions` for `AskUserQuestion` |
| `control_cancel_request` | `Withdrawn` |
| `result` | `Failed` on error, `CutShort` at `max_tokens`, `Refused` on `refusal`, else `Finished` |

Background tasks become jobs. `Protocol/Tools.cs` maps tools to kinds (`Bash` is a command, `Edit` a change…); MCP tools show as `server: action`.

### Usage

`UsageAsync` runs `claude -p /usage --no-session-persistence --output-format stream-json --verbose`. `Protocol/UsageReport.cs` finds the `usage_report` line and reads `rate_limits`: each limit's percent, `resets_at`, and a severity other than `normal` as close; it is named by its group, like "Current session" or "This week", with a model or surface scope. Enabled `extra_usage` becomes the spending, "Extra usage this month", from cents.
