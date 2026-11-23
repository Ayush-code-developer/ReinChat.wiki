# ReinChat

**A configurable chat management plugin for Minecraft servers.**

ReinChat brings chat formatting, channel management, player communication, and moderation tools together in one configurable plugin.

Designed around YAML configuration, ReinChat lets server administrators customize chat behavior and presentation to suit their server.

---

## Features

### Chat & Formatting
- Configurable public chat formatting.
- Rank/group prefixes and formats.
- Dedicated chat channels with configurable commands and aliases.
- Configurable message styling using MiniMessage formatting.
- Scoreboard team support for rank display in chat.

### Player Customization
- Chat tags with configurable display text and permissions.
- Chat color presets, including solid colors and gradients.
- Custom hex color selection.
- Interactive menus for selecting tags and colors.
- Nickname management.
- Custom join and leave messages selectable through interactive menus.

### Communication
- Private messages and replies.
- Player ignore functionality.
- Permission-controlled SocialSpy.
- AFK status messages.
- Configurable join, quit, welcome, and death messages.
- Cross-server public chat, private messages, and chat channels through proxy integration.

### Moderation & Administration
- Configurable chat filters.
- Spam, caps, and link filtering options.
- Chat offense tracking with SQLite and MySQL storage.
- Public chat muting and clearing.
- Scheduled and manual broadcasts.
- Administrative commands, including `/sudo`.
- Configurable item, inventory, and ender-chest previews in chat.

### Chat Games
- Five configurable chat games:
  - Unscramble
  - Quick Math
  - Trivia
  - Reaction
  - Fill the Blanks
- Configurable intervals, time limits, and player requirements.
- Weighted reward selection with console-executed commands.

### Integrations & Dependencies
- **ReinCore** — Required companion plugin; must be installed separately.
- **PlaceholderAPI** — Optional integration.
- **Velocity** — Optional proxy companion for cross-server communication.
- **BungeeCord** — Optional proxy companion for cross-server communication (Beta).

---

## Getting Started

New to ReinChat? Start with the relevant guide:

- [Installation](Installation) — Requirements and installation instructions.
- [Commands](Commands) — Available commands and usage.
- [Permissions](Permissions) — Permission nodes and access control.
- [Configuration](Configuration) — Configuration files and customization.

## Feature Documentation

- [Chat Channels](Chat-Channels)
- [Network & Cross-Server Communication](Network-and-Cross-Server-Communication)
- [Tags & Chat Colors](Tags-and-Chat-Colors)
- [Private Messaging & SocialSpy](Private-Messaging-and-SocialSpy)
- [Chat Filters](Chat-Filters)
- [Chat Games & Rewards](Chat-Games-and-Rewards)
- [Broadcasts](Broadcasts)
- [Item & Inventory Previews](Item-and-Inventory-Previews)
- [PlaceholderAPI](PlaceholderAPI)
- [Troubleshooting](Troubleshooting)

---

## Project Information

| Property | Details |
|---|---|
| Plugin | ReinChat |
| Current version | 1.1.0 |
| Author | zRein |
| Backend platform | Paper |
| Proxy platforms | Velocity, BungeeCord (Beta) |
| Configuration | YAML |
| Database support | SQLite, MySQL |
| Optional integration | PlaceholderAPI |
| Required dependency | ReinCore |

---

## Support & Issues

If you encounter a problem, first check the [Troubleshooting](Troubleshooting) guide.

When reporting an issue, include:
- Your ReinChat version.
- Your Paper server version.
- Your proxy platform and version, if applicable.
- Relevant console errors.
- The configuration involved, with sensitive information removed.

Never share private webhook URLs, credentials, or other secrets in public reports.

---

*ReinChat Wiki — documentation for server administrators and users.*