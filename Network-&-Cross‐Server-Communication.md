
# Network & Cross-Server Communication

ReinChat supports cross-server communication through a proxy companion plugin. This allows players on different backend servers to communicate through shared public chat, private messages, and dedicated chat channels.

## Requirements

- A Velocity proxy (or BungeeCord, using the corresponding ReinChat proxy companion).
- ReinChat installed on every backend server.
- The matching ReinChat proxy companion installed on the proxy.
- Compatible ReinChat versions across all components.

## Installation

### 1. Install the proxy companion

Place the appropriate proxy companion JAR in your proxy's `plugins` directory:

- Velocity: `ReinChat-Velocity.jar`
- BungeeCord: `ReinChat-BungeeCord.jar`

Restart the proxy.

### 2. Configure each backend

Open `plugins/ReinChat/config.yml` on every backend server.

Find the `network` section and enable it:

```yaml
network:
  enabled: true
```

This is the master switch. Cross-server functionality will remain disabled if this is set to `false`, regardless of the individual feature settings.

### 3. Configure network features

The network section provides individual controls:

```yaml
network:
  enabled: true

  public-chat: true
  channels: true
  private-messages: true
  mute: false
  broadcast: true
```

| Setting | Description |
|---|---|
| `enabled` | Master switch for network communication. |
| `public-chat` | Shares public chat between backend servers. |
| `channels` | Enables cross-server communication for eligible custom channels. |
| `private-messages` | Allows `/msg` and `/r` to reach players on other servers. |
| `mute` | Synchronizes `/mutechat` across the network. |
| `broadcast` | Shares broadcasts across backend servers. |

### 4. Configure individual channels

Custom channels can independently opt out of network communication.

For example, in `channels/staff.yml`:

```yaml
network: false
```

This prevents the channel from participating in cross-server communication, even when `network.channels` is enabled globally.

This is useful when you want certain channels to remain local to individual servers.

## Important Notes

- `network.enabled` requires a full server restart when changed.
- Individual feature switches can be changed using `/reinchat reload`.
- Enable the network section on every backend server.
- A backend needs at least one connected player for plugin-message delivery through the proxy.
- Messages sent to a backend with no connected players are not guaranteed to be delivered.
- Network communication requires compatible protocol versions across all components.

## Example Configurations

### Share everything

```yaml
network:
  enabled: true
  public-chat: true
  channels: true
  private-messages: true
  mute: true
  broadcast: true
```

### Share only public chat and private messages

```yaml
network:
  enabled: true
  public-chat: true
  channels: false
  private-messages: true
  mute: false
  broadcast: false
```

### Keep staff chat local

Keep `channels: true` in the main configuration and add this to `channels/staff.yml`:

```yaml
network: false
```