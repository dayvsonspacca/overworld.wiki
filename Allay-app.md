Allay is where you hire the agents every app can use: you see whether each one is ready on this machine, choose how it starts and how much of your plan it has used. It lives in `apps/Allay` and is built on the [[Allay]] part.

![Allay with Claude Code hired](https://raw.githubusercontent.com/dayvsonspacca/overworld/main/.github/assets/screenshots/allay.png)

## Hiring for every app

The app keeps no agents of its own. `Program.cs` builds a `Crew` with Claude Code on its roster and the staff file in Allay's [[Chest]] folder:

```csharp
var app = new AppIdentity("allay");
var data = DataDirectory.For(app.Name);
var crew = new Crew([new ClaudeCode(Path.Combine(data, "claude-code", "skills"))], new StaffFile(data));
```

[[Crafter|Crafter app]] builds a crew over the same `agents.json`, so an agent hired here is the one Crafter offers. As the window says, every app that runs agents offers the hired ones.

The window lists the agents with a headcount ("1 of 1 hired") and shows the one picked: its name, color, summary and standing, like "Hired · Ready" (`Presentation/AgentsViewModel.cs`, `Presentation/AgentViewModel.cs`).

## Readiness

Opening the window checks every agent at once; Ctrl+R, or the button at the end of the title bar, checks them all again (`Desktop/Shortcuts.cs`). While a check runs the state reads "Checking…". A blocked agent shows what is wrong and, when it has one, the command that fixes it, like `claude auth login`.

**Hire** works only for a ready agent that is not hired yet; **Let go** for a hired one. `Crew` checks again when hiring, so an agent that is not ready is refused even from the command line.

## How it starts

Once hired, an agent shows what it **starts with** (hidden until then: "Hire it to choose the mode, model and effort it starts with"):

- **Mode**: auto "does what it needs", edits "changes files, but asks before anything else", plan "only plans";
- **Model**: "Default model" or one the agent offers;
- **Effort**: default or max.

Each pick runs `agents-configure` at once and the card shown is the one it returns. Apps start new chats with this setup; [[Crafter|Crafter app]] lets a chat change it for itself.

## Usage

A metered agent that is ready shows its **usage** (`Presentation/UsageViewModel.cs`): a row per limit with its percent, whether it is close and when it resets ("Resets in 12 min", "tomorrow at 9:00 AM", "Mon at…"), and the spending with its cap, like "$3.20 of $50.00". It is measured after each check, with the time it was checked; an agent that reports nothing says "It reports no limits and nothing spent."

## Operations

The same five operations are the app's command line and its MCP tools, served by `AppHost` like every app's (see [[How an operation travels]]):

| Command | What it does |
|---|---|
| `overworld:allay agents list` | the agents, whether each is hired, its setup and its models |
| `overworld:allay agents check --agent claude-code` | whether it is ready and, if not, what to do |
| `overworld:allay agents hire --agent claude-code` | hires it; `--hired false` lets it go |
| `overworld:allay agents configure --agent claude-code --mode plan` | sets `--mode`, `--model` (or `default`) and `--effort`; what is left out stays |
| `overworld:allay agents usage --agent claude-code` | limits, resets and spending |

Running `overworld:allay` with no arguments opens the window.

## Lights

`agents-hire` and `agents-configure` light the `agents` signal on the [[Beacon]] when they succeed (`Crew.Signal`). Crafter follows it and checks its hired agents again, so its gate opens or shuts wherever the change came from: this window, the command line or an agent over MCP.

## How the app is split

- `Overworld.Apps.Allay.Presentation`: the view models, over `Operation<TInput, TOutput>` values and a `TimeProvider`, with no Avalonia; it references only `Overworld.Allay`. `Overworld.Apps.Allay.Presentation.Tests` drives them with fake agents.
- `Overworld.Apps.Allay.Desktop`: `Program.cs`, which wires the crew, the [[Beacon]] client and the operations; `AgentsView.axaml`; and the shortcuts. It references `Overworld.Allay.ClaudeCode`, [[Desktop]] and `Overworld.Hosting`.
