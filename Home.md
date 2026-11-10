Overworld is a Linux desktop environment and the C# behind it, in one repository: a Hyprland session, a shell in Quickshell, apps whose windows are pages of HTML, agents that work alongside you in every app, and a daemon that ties them together. This wiki explains how it is built.

## The idea

Everything Overworld can do is an **operation**: defined once, with its input and its result, and reached three ways, from the command line, from agents over MCP and from the apps' windows. A daemon answers the environment's operations; each app answers its own. When something changes, a signal tells whoever cares, so the shell and the apps react without polling.

An app keeps its logic and view models in C# and draws its window as a page, mirrored to it as they change. Agents talk in Allay's own service, so a chat outlives the window that shows it, and an agent reaches each app through the app's own operations.

Parts are named after Minecraft blocks and mechanics; apps after ordinary items.

## Map

**Getting started**
- [[Building from source]]
- [[How an operation travels]]
- [[How an app opens inside another]]
- [[How a chat works]]

**Parts**
- [[Bedrock]]: operations, results and errors, and lending; the core every part is built on
- [[Chest]]: where Overworld keeps its data
- [[Redstone]]: carries operations between processes
- [[Beacon]]: signals what changed
- [[Bell]]: notices that ask, kept until answered
- [[Allay]]: agents, their sessions and their usage, the service that holds every chat, and the chat any app can show; Claude Code is the first agent
- [[Web]]: how every app draws its window: the page and its mirror, Glass, the window, and the kit of shared components
- [[Daemon]]: the background process that keeps the shell and Allay alive and answers the desktop's operations
- [[Seed]]: installs Overworld on an Arch machine

**Apps**
- [[Crafter|Crafter app]]
- [[Allay|Allay app]]
- [[Dye|Dye app]]
- [[Painting|Painting app]]

**The desktop**
- [[Shell]]
- [[Hyprland]]
- [[Themes]]

## Stack

.NET and C#; React and TypeScript built by Vite for the apps' pages; Tauri, in Rust, for Glass, the window they are drawn in; Quickshell (QML); Hyprland with a Lua config; zsh.
