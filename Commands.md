# Commands

This page lists the commands available in ReinChat, including player commands and administrative commands.

Commands that require permissions will only work for players or command senders with the appropriate access.

## Player Commands

### Chat & Communication

| Command | Aliases | Description |
|---|---|---|
| `/help` | — | Displays the help menu. |
| `/msg <player> <message>` | `/tell`, `/whisper`, `/w` | Sends a private message to another player. |
| `/r <message>` | `/reply` | Replies to your last private conversation. |
| `/ignore <player>` | — | Toggles whether you ignore a player's private messages. |

### Chat Customization

| Command | Aliases | Description |
|---|---|---|
| `/tags` | `/tag` | Opens the tag selection menu. |
| `/chatcolor` | `/chatcolors` | Opens the chat color selection menu. |
| `/afk` | — | Toggles your AFK status. |
| `/nick <nickname\|off>` | — | Sets or resets your nickname. |

Available tags, chat colors, and customization options depend on your configuration and permissions.

### Public Chat

| Command | Aliases | Description |
|---|---|---|
| `/global [message]` | `/g` | Sends a message to public chat or returns you to public chat when used without a message. |

## Chat Channels

ReinChat supports configurable chat channels. Each channel can have its own command, aliases, permissions, and formatting.

Channel commands and aliases depend on your server's configuration. Refer to the channel configuration files in `plugins/ReinChat/channels/` for the commands available on your server.

## Administrative Commands

### ReinChat Management

| Command | Description |
|---|---|
| `/reinchat` | Displays the appropriate help menu. |
| `/reinchat help` | Displays the help menu. |
| `/reinchat reload` | Reloads ReinChat configuration and plugin settings. |
| `/reinchat view <id>` | Opens a supported inventory snapshot using its ID. |


## Chat Moderation

| Command | Description |
|---|---|
| `/mutechat` | Toggles public chat moderation. When network mute is enabled, the mute state is synchronized across servers. |
| `/clearchat` | Clears the chat for online players. The number of blank lines is configurable in `config.yml`. |

## Chat Games

| Command | Description |
|---|---|
| `/chatgames start` | Starts a randomly selected enabled game. |
| `/chatgames start <type>` | Starts a specific game type. |
| `/chatgames stop` | Stops the currently running game. |
| `/chatgames list` | Lists available game types. |


### Private Message Monitoring

| Command | Aliases | Description |
|---|---|---|
| `/socialspy` | `/spy` | Toggles SocialSpy for monitoring private messages. |

### Broadcasts

| Command | Aliases | Description |
|---|---|---|
| `/broadcast <message>` | `/bc` | Sends a server-wide broadcast. |

### Nickname Administration

| Command | Description |
|---|---|
| `/nick <player> <nickname\|off>` | Sets or resets another player's nickname. |

### Sudo

| Command | Description |
|---|---|
| `/sudo <player> <command>` | Executes a command as the specified player. |
| `/sudo <player> c:<message>` | Makes the specified player send a chat message. |

Use `/sudo` carefully, as it performs actions under the target player's identity.

## Chat Display Shortcuts

The following shortcuts can be used in chat messages when the corresponding feature is enabled.

| Shortcut | Description |
|---|---|
| `[item]` or `[i]` | Displays your held item in chat. |
| `[inv]` or `[inventory]` | Displays an interactive inventory preview. |
| `[ec]` or `[enderchest]` | Displays an interactive ender-chest preview. |

These features may be subject to permissions and cooldowns.

## Permissions

For the complete list of permission nodes and their default access levels, see the [Permissions](Permissions) page.

## Notes

- Some commands require specific permissions.
- Available channel commands depend on your server's channel configuration.
- Feature availability may depend on the plugin configuration and optional integrations.