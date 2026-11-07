Allay is how Overworld talks to coding agents. `src/Overworld.Allay` says what an agent, a session and a conversation are, in Overworld's own words; `src/Overworld.Allay.ClaudeCode` makes Claude Code speak them. [[Crafter|Crafter app]] codes against the first and only names Claude Code where it starts up; the [[Allay|Allay app]] is where agents are hired.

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

A skill points at its instructions file; a `ToolServer` is an MCP endpoint with a token, the tools free to use and how long to wait. When something changes, the app calls `Rebrief` with the new brief; `Brief.Since` turns it into a `BriefChange` (rules and skills added and removed, a new context, tools changed), so the agent is told only the difference.

## Hiring

`Hiring/Crew.cs` holds the roster and the staff file, `agents.json` in Allay's [[Chest]] folder (`DataDirectory.For("allay")`). It records which agents are hired and each one's `Setup`: a `Mode` (`Auto`, `Edits`, `Plan`), a model (none means the agent's default) and an `Effort` (`Default`, `Max`). Only a ready agent can be hired. Hiring and configuring light the `agents` signal on the [[Beacon]], so every app follows.

The operations are `agents-list`, `agents-check`, `agents-hire`, `agents-configure` and `agents-usage`; the [[Allay|Allay app]] serves them.

## Metering

`Metering/Usage.cs` is a list of `Limit`s (a name, a percent used, when it resets, whether it is close) and an optional `Spending` (a name, what was spent, the currency and a cap). `Crew.UsageAsync` asks an `IMetered` agent, and answers `agent.unmetered` for the others.

## Claude Code

`ClaudeCode` (`src/Overworld.Allay.ClaudeCode/ClaudeCode.cs`) is the agent `claude-code`, colored `#D97757`. It is ready when `claude --version` answers a version and `claude auth status --json` says it is signed in; otherwise it is blocked with the install or sign-in command.

### A session

A session runs `claude -p` with stream-json in and out (`Cli/Options.cs`), the permission prompt on stdio and the mode as `--permission-mode` (`auto`, `acceptEdits`, `plan`), plus `--model`, `--effort` and `--resume` when they apply. `Session.cs` adds the brief: the system prompt via `--append-system-prompt` (written by `Cli/BriefText.cs`), the tool servers via `--mcp-config`, their free tools via `--allowedTools`, and the skills copied to a shelf under `claude-code/skills` reached with `--add-dir`. Slash commands are off, and `Cli/Launcher.cs` turns off CLAUDE.md files and memory, so the brief is all it is told. A rebrief goes in front of the next prompt as a `<brief-update>`.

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
