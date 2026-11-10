The bell carries notices that need you. An app rings it, the shell shows the notice, you answer it there, and the app collects your answer. The [[Daemon]] keeps every notice until it is answered or withdrawn. The code is in `src/Overworld.Bell`.

## A notice

`Notice` (`Notice.cs`) holds what was rung, plus what the daemon adds to it:

- `id`, given by the daemon; `from`, the app id that rang, like `crafter`; `rung`, the time
- `title`, and optionally `body`, `context` (where in the app it comes from) and `color` (a hex dot for the agent behind it)
- `ask`, what it asks, or nothing for a notice that only tells
- `quiet`: keep it in the control center without a toast, for when it is already on screen
- `reply`, empty while the notice waits; `opened`, set when you asked to see where it comes from

`ask` comes in one of two shapes, told apart by `type` (`Ask.cs`):

- **`questions`**: a list of `Question(header, text, several, choices)`. Each `Choice` has a `label` and an optional `detail`. With `several`, more than one choice can be picked. The shell also lets you answer each question in your own words.
- **`buttons`**: an optional `subject` (shown as code, like the command a permission is about) and the buttons `offered`. Each `Button` has a `key`, a `label` and a `tone`: `Plain`, `Primary` or `Danger` (`Button.cs`).

## Replies

`Reply` comes in three shapes, told apart by `type` (`Reply.cs`):

- **`answered`**: one `Picked(labels, written)` for each question, giving the labels picked and your own words, if any
- **`pressed`**: the `key` of the button pressed
- **`skipped`**: for questions you'd rather not answer

The board only accepts a reply that fits the ask. `answered` needs as many picks as there are questions, `pressed` needs a key that was offered, and `skipped` is for questions only. Anything else fails with `bell.reply_unfit`. A notice already answered fails with `bell.answered` (`NoticeBoard.cs`).

## Operations

All of them are answered by the daemon. Each one that changes a notice lights `bell` on the [[Beacon]].

| Operation | What it does |
|---|---|
| `bell-ring` | Keeps a new notice and returns it with its id. `from` and `title` can't be empty. |
| `bell-list` | Lists the notices still waiting, oldest first. |
| `bell-answer` | Gives a notice its `reply`. |
| `bell-open` | Asks the app that rang to show where the notice comes from. The notice keeps waiting. |
| `bell-withdraw` | Removes a notice that no longer needs you, like a question answered in the app itself. |
| `bell-collect` | Hands an app (`from`) its notices that were answered or opened since it last collected. Answered ones leave the board; opened ones go back to plain waiting. |

From the command line, the `ask` option takes JSON:

```sh
overworld bell ring --from crafter --title "Claude asks" --ask '{
  "type": "questions",
  "asked": [{ "header": "Storage", "text": "Where?", "several": false,
              "choices": [{ "label": "Chest", "detail": null }] }]
}'
```

This is the ring read in `tests/Overworld.Bell.Tests/BellJsonTest.cs`. Every field of a question and a choice must be present, even when it is `null`, and `type` comes first.

## BellClient

Apps talk to the bell through `BellClient` (`BellClient.cs`), which sends the operations over [[Redstone]]:

```csharp
public Task<Result<Notice>> RingAsync(RingBell ring, CancellationToken token)
public Task<Result<Notice>> WithdrawAsync(string id, CancellationToken token)
public Task<Result<IReadOnlyList<Notice>>> CollectAsync(string from, CancellationToken token)
```

## Kept across restarts

`NoticeBoard` keeps all notices in one [[Chest]] file, `~/.local/share/overworld/bell/notices.json`, and deletes the file when no notice is left. Answered notices stay in the file until their app collects them. Notices survive restarts of the shell and the daemon (`KeepsWhatRangAcrossRestarts` in `NoticeBoardTest.cs`).

## In the shell

`config/quickshell/overworld/notifications/Bell.qml` calls `bell-list` when it loads, when the daemon connects, and each time `bell` is lit.

- **Toast.** A new notice that is not `quiet` pops up as a `BellToast`, unless Do Not Disturb is on. It doesn't time out; it waits for an answer. Once answered, it shows how it ended for a moment ("✓ Allow once", "Skipped", or "Answered in Crafter" if you answered elsewhere) and leaves. Closing it only hides the toast.
- **Control center.** Waiting notices are listed under **Waiting on you**, with a count (`control/NoticesPage.qml`). Each `BellCard` opens to answer in place. The taskbar's count adds them to the ordinary notifications.

`Ask.qml` draws the ask. Questions come one at a time, with a field for your own words and **Open**, **Skip** and **Next** / **Answer**. Buttons are drawn in their tone.

## How agents use it

Every chat with an agent rings when the agent waits on you, through [[Allay]]'s `Bells/` (`src/Overworld.Allay/Bells`). `RequestBell` turns the request into a notice:

- A **permission** becomes buttons titled like "Run a command?", with the subject it is about: **Deny** (danger), **Always allow** (when it can be remembered) and **Allow once** (primary).
- An agent's **questions** become questions titled "A question".

`Ringer` rings as one sender, calls `bell-collect` on each `bell` signal, turns a reply into the agent's decision and an open into bringing the chat up. A notice is withdrawn when you answer in the chat itself or the agent drops the request.

Who rings depends on who watches the chat (see [[How a chat works]]):

- **The app showing it**: the [[Crafter|Crafter app]] rings from `crafter`, with the project and chat as context; [[Dye|Dye app]] and [[Painting|Painting app]] ring from `dye` and `painting`. The notice is `quiet` when that chat is on screen in a focused window. An app withdraws all it rang when it closes.
- **Allay's service**, when no app watches the chat: it rings from `allay`, and an open runs the command the app left to bring the chat back, like `crafter summon <folder> <chat>`.
