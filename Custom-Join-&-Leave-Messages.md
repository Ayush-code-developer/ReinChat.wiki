# Custom Join & Leave Messages

ReinChat allows players to personalize the messages displayed when they join or leave the server through interactive selection menus.

Players can choose from multiple predefined message styles, each with its own display name, message format, icon, and permission requirement.

## Opening the Menus

Players can access their message selection menus using:

| Command | Alias | Description |
|---|---|---|
| `/joinmessage` | `/joinmsg` | Open the join message selection menu. |
| `/leavemessage` | `/leavemsg`, `/quitmessage` | Open the leave message selection menu. |

Both commands have their own permissions:

- `reinchat.joinmessage`
- `reinchat.leavemessage`

Both permissions are granted to everyone by default.

## Selection Menus

The menus allow players to browse available message styles and select the ones they want to use.

Each menu entry can display:
- A customizable name.
- An item icon.
- An optional description.
- A preview of the actual message.
- An unlocked, locked, or equipped status.

Players can also:
- Browse multiple pages.
- Switch between the join and leave message menus.
- Reset their selection to the server default.

Messages that players do not have permission to use appear as locked entries.

## Configuration

All join and leave message options are configured in:

`plugins/ReinChat/joinquit.yml`

### Enabling the Menu

The `enabled` setting controls whether the selection menus are available.

```yaml
enabled: true