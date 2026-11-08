The shell is Overworld's desktop: the wallpaper, the taskbar, the start menu, the control center, notifications, the lock screen and screen captures. It is written in QML for [Quickshell](https://quickshell.org) and lives in `config/quickshell/overworld`, which [[Seed]] links to `~/.config/quickshell/overworld`. The [[Daemon]] starts it with `qs -p <folder>` (the folder is `$OVERWORLD_SHELL`, or that link) and restarts it if it crashes.

`shell.qml` puts it together: a wallpaper on every screen, the taskbar on the primary one, the lock screen, the capture layer and `Borders`, which keeps Hyprland's window borders in the theme's colours.

## Wallpaper

`wallpaper/Wallpaper.qml` is a background layer on each screen. It shows the first file named `wallpaper` or `wallpaper.*` in `~/.config/overworld`, cropped to fill; until there is one, it draws `Facets` instead.

## Taskbar and start menu

![The start menu](https://raw.githubusercontent.com/dayvsonspacca/overworld/main/.github/assets/screenshots/start-menu.png)

`taskbar/Taskbar.qml` is a bar along the bottom with the start button, the open windows grouped by app, and a status button on the right. Pinned apps come first in the task list; hovering a task shows a window preview, and a right click opens its menu.

`menu/StartMenu.qml` holds every installed app in a list with a search box, a grid of pinned apps, and a footer with your name and picture and the session actions: Lock, Sign out, Sleep, Restart and Shut down. It is built once and only shown or hidden, so it opens without building its list and icons again; hiding it clears the search and scrolls back to the top.

Pins belong to the daemon. `apps/PinList.qml` asks for them with `pins-list` for a place, `menu` or `taskbar`, and changes them with `pins-add` and `pins-remove`, over the daemon's socket (`daemon/Daemon.qml`).

## Control center

![The control center](https://raw.githubusercontent.com/dayvsonspacca/overworld/main/.github/assets/screenshots/control-center.png)

The status button opens `control/ControlCenter.qml` on one of its pages, picked from a rail: General (quick tiles for wired, Wi‑Fi and night light, battery, volume and media), Wi‑Fi, Sound, Notices, Agenda (a calendar) and the system tray. Clicking the page already open closes it.

## Notifications

Two kinds of notice arrive, and both show as toasts at the bottom right and in the Notices page.

- **Ordinary notifications**, over D-Bus: `notifications/Notifications.qml` runs a `NotificationServer`. Their toasts leave after five seconds, or the notification's own timeout, up to twice that. Clicking one runs its default action.
- **The [[Bell]]'s notices**, rung by Overworld's apps through the daemon. `notifications/Bell.qml` lists them with `bell-list`, answers with `bell-answer` and opens the app with `bell-open`. Their toasts don't time out: they wait for an answer, and say how it ended, such as "Answered in Crafter", before leaving.

The Bell's toasts come first, at most three toasts show at once, and none show while the control center is open. Do not disturb, a switch on the Notices page, keeps new toasts away. The Notices page lists the Bell's notices under **Waiting on you**, with their count, where they can be answered too.

## Lock screen

`lock/LockScreen.qml` uses Wayland's session lock. The lock view shows a clock, your picture, media controls and a password field, checked by PAM with the `login` config (`session/Locker.qml`).

## Captures

`capture/Capture.qml` takes screenshots. `open` shows an overlay to pick a region; `screen` takes the whole screen. The picture goes to `Screenshots` in your pictures folder (from `xdg-user-dir PICTURES`), is copied to the clipboard with `wl-copy`, and a notification offers Open and Show in folder. Hyprland lets only Quickshell capture the screen (see [[Hyprland]]).

## IPC

Each part that something outside can open has an `IpcHandler`. [[Hyprland]]'s binds call them, except the start menu's: Super reaches it through a global shortcut, `overworld:menu`, a `GlobalShortcut` in `taskbar/Taskbar.qml` that Hyprland triggers over Wayland without starting a process, which saves about 70 ms on each press. Its IPC call still works from a terminal.

| Call | Does |
|---|---|
| `qs -p <shell> ipc call menu toggle` | Opens or closes the start menu. |
| `qs -p <shell> ipc call control toggle` | Opens the control center on General. |
| `qs -p <shell> ipc call lock lock` | Locks the session. |
| `qs -p <shell> ipc call capture open` | Captures a region. |
| `qs -p <shell> ipc call capture screen` | Captures the whole screen. |

## The theme

`theme/Theme.qml` is a singleton every other file reads from. It parses `~/.config/overworld/theme.json` (under `$XDG_CONFIG_HOME` when set) and exposes its colours by role, a few type sizes (`callout`, `content`, `title2`), radii (`small`, `control`, `panel`) and the mono font. The shell's own measures, like the bar's height or the start menu's size, are fixed there. `light` is true when the background's lightness is above half. See [[Themes]].

```qml
readonly property var theme: JSON.parse(file.text() || '{"colors":{},"font":{"sizes":{}},"radii":{}}')

readonly property color background: theme.colors.background
readonly property color accent: theme.colors.accent
```

## Signals

`daemon/Beacon.qml` connects to the [[Beacon]]'s socket, `$XDG_RUNTIME_DIR/overworld-beacon.sock`, and raises `lit(name)` for each signal. Each part rereads only what the signal names:

```qml
Connections {
    target: Beacon

    function onLit(name: string): void {
        if (name === "theme")
            file.reload();
    }
}
```

- `pins`: `PinList` reloads the pins.
- `theme`: `Theme` rereads `theme.json`, and `Borders` runs `hyprctl reload` so Hyprland picks up the new border colours.
- `bell`: `Bell` relists the notices.
- `profile`: the avatar reloads your picture.
