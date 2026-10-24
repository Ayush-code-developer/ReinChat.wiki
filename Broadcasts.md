# Broadcasts

ReinChat supports automatic scheduled broadcasts and manual broadcasts sent by staff. Broadcast messages can include formatting, hover text, and clickable actions.

## Manual Broadcasts

Use the following command to send a server-wide broadcast:

`/broadcast <message>`

The `/bc` alias is also available.

Manual broadcasts can be enabled or disabled in `broadcasts.yml`:

```yaml
manual:
  enabled: true
  permission: "reinchat.broadcast"
```

The default permission declared by ReinChat is `reinchat.broadcast`, which is granted to operators by default. Operators with `reinchat.admin` also inherit this permission.

## Automatic Broadcasts

Automatic broadcasts are configured in:

`plugins/ReinChat/broadcasts.yml`

### General Settings

| Setting | Description |
|---|---|
| `enabled` | Enables or disables automatic broadcasts. |
| `interval-seconds` | Time between automatic broadcasts, in seconds. |
| `cycle` | When enabled, messages are sent in order and the cycle repeats. |

For example, an interval of `300` seconds means five minutes between broadcasts.

### Broadcast Formatting

The `format` section controls the prefix and separator used when formatting broadcasts.

```yaml
format:
  prefix: "<dark_gray>[<#b00b69>Broadcast</#b00b69><dark_gray>] <gray>"
  use-prefix: false
  separator: ""
```

| Setting | Description |
|---|---|
| `prefix` | Text displayed before a broadcast message. |
| `use-prefix` | Controls whether automatic broadcasts include the prefix. |
| `separator` | Text inserted between the prefix and message. Leave empty for no separator. |

### Broadcast Messages

Messages are defined under the `messages` list. Each entry can contain:

- `message` — The broadcast text.
- `hover` — Additional text displayed when a player hovers over the message.
- `click` — An optional click action and its associated value.

Supported click actions shown in the configuration include:

| Action | Description |
|---|---|
| `open_url` | Opens the configured URL. |
| `run_command` | Runs the configured command when clicked. |
| `suggest_command` | Suggests the configured command in the player's chat input. |

For example, a clickable help announcement can be configured like this:

```yaml
- message: "<#55ffcc>Need help? <gray>Ask a staff member."
  hover: "<#55ffcc>Need assistance?<newline><dark_gray>Click to get help."
  click:
    action: "run_command"
    value: "/help"
```

You can create multiple entries under `messages` to provide different announcements, tips, and reminders.

## Formatting

Broadcast text supports MiniMessage-style formatting, including colors and gradients. The example configuration also uses `<newline>` for multi-line hover text.

Placeholders such as `%server_online%` and `%server_max_players%` can appear in messages and hover text, as shown in the provided configuration.

## Reloading Configuration

After editing `broadcasts.yml`, use:

`/reinchat reload`

Check the console for errors if your changes do not take effect.

## Troubleshooting

### Automatic broadcasts are not appearing

- Check that `enabled` is set to `true`.
- Verify `interval-seconds`.
- Make sure the `messages` list contains entries.
- Check the console for configuration or reload errors.

### Manual broadcasts do not work

- Confirm `manual.enabled` is set to `true`.
- Check the permission configured under `manual.permission`.
- Verify that the sender has the required permission.

### Clickable actions do not work

- Check the `click.action` and `click.value` for the relevant message.
- For `open_url`, verify the URL.
- For command actions, verify the configured command.

---

For related information, see [Commands](Commands), [Permissions](Permissions), and [Configuration](Configuration).