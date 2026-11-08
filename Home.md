Overworld is a Linux desktop environment and the C# behind it, in one repository: a Hyprland session, a shell in Quickshell, apps in Avalonia and a daemon that ties them together. This wiki explains how it is built.

## The idea

Everything Overworld can do is an **operation**: defined once, with its input and its result, and reached three ways, from the command line, from agents over MCP and from the apps' windows. A daemon answers the environment's operations; each app answers its own. When something changes, a signal tells whoever cares, so the shell and the apps react without polling.

Parts are named after Minecraft blocks and mechanics; apps after ordinary items.

## Map

**Getting started**
- [[Building from source]]
- [[How an operation travels]]
- [[How an app opens inside another]]

**Parts**
- [[Bedrock]]: operations, results and errors, and lending; the core every part is built on
- [[Chest]]: where Overworld keeps its data
- [[Redstone]]: carries operations between processes
- [[Beacon]]: signals what changed
- [[Bell]]: notices that ask, kept until answered
- [[Allay]]: agents, their sessions and their usage, with Claude Code as the first one
- [[Desktop]]: what every app window shares, and the frame an app shows another's thing in
- [[Daemon]]: the background process that keeps the shell alive and answers the desktop's operations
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

.NET and C#, Avalonia (with WebKitGTK for Painting), Quickshell (QML), Hyprland with a Lua config, zsh.
