
# Tags & Chat Colors

ReinChat allows players to customize their appearance in chat using configurable tags and chat colors. Server administrators can define available options, control access through permissions, and group multiple options into permission bundles.

## Chat Tags

Chat tags are displayed alongside a player's name in chat. Each tag can have its own display text, permission requirement, and description.

### Using Tags

Open the tag selection menu with:

`/tags`

You can also use the `/tag` alias.

Select an available tag from the menu to equip it. Tags you don't have permission to use are not available for selection.

To equip a tag directly, use:

`/tags <tag>`

Replace `<tag>` with the tag's configured ID.

To remove your selected tag, use:

`/tags off`

The `none` and `reset` options can also be used to remove the selected tag.

### Configuring Tags

Tags are configured in:

`plugins/ReinChat/tags.yml`

Each top-level key defines a tag. For example:

```yaml
vip:
  display: "<gold>[VIP]"
  permission: "reinchat.tag.vip"
  description: "<gray>A special tag for VIP players."
```

The available settings are:

| Setting | Description |
|---|---|
| `display` | The text displayed as the tag in chat. Supports MiniMessage formatting. |
| `permission` | The permission required to equip the tag. |
| `description` | The description displayed when hovering over the tag in chat or viewing it in the menu, where applicable. |

The top-level key, `vip` in this example, is the tag's ID. Use this ID when selecting the tag or referencing it in a permission bundle.

If the `permission` value is empty, the tag does not require an individual permission. A tag included in a permission bundle can also be unlocked through that bundle.

## Chat Colors

Chat colors let players customize the color of their messages. ReinChat supports configured solid colors, gradients, and custom hexadecimal colors.

### Opening the Chat Color Menu

Use:

`/chatcolor`

The `/chatcolors` alias is also available.

The menu provides options for browsing configured solid colors and gradients, entering a custom hexadecimal color, and resetting your selection.

### Selecting a Preset

You can select a configured color by name:

`/chatcolor <name>`

Replace `<name>` with the ID of a configured color preset.

The preset must exist in your configuration, and you must have permission to use it.

### Using a Custom Hex Color

Players with the required permission can select a custom hexadecimal color through the menu or command:

`/chatcolor #FF55AA`

A hexadecimal color uses the format `#RRGGBB`, where each pair represents the red, green, and blue components of the color.

Custom hexadecimal colors require `reinchat.color.hex`, unless the player has administrative access.

### Resetting Your Color

Use:

`/chatcolor reset`

The `none` and `off` options can also be used to remove your selected color.

### Configuring Color Presets

Color presets are defined in:

`plugins/ReinChat/config.yml`

Presets are stored under the `chat-colors` section. For example:

```yaml
chat-colors:
  red: "<#FF5555>"
  aqua: "<#55FFFF>"
  sunset: "<gradient:#FF5F6D:#FFC371>"
  rainbow: "<rainbow>"
```

Each key is the preset's ID, and its value defines the MiniMessage color styling applied to the player's chat message.

The example above illustrates supported formatting styles. You can add or modify presets to suit your server.

## Permission Bundles

Permission bundles allow administrators to grant access to multiple configured tags and colors through a single permission.

Bundles are configured in:

`plugins/ReinChat/permission-bundles.yml`

For example:

```yaml
bundles:
  vip:
    permission: "reinchat.bundle.vip"
    colors:
      - "red"
      - "aqua"
    tags:
      - "vip"
```

In this example, a player with `reinchat.bundle.vip` can use the listed colors and tags, provided those options exist in the corresponding configuration files.

### Bundle Settings

| Setting | Description |
|---|---|
| `permission` | The permission required to unlock the bundle. If omitted, it defaults to `reinchat.bundle.<id>`. |
| `colors` | A list of configured color preset IDs included in the bundle. |
| `tags` | A list of configured tag IDs included in the bundle. |

Make sure every referenced color and tag exists in its respective configuration file. ReinChat logs a warning when a bundle references an unknown option.

## Permissions Overview

The following permissions control access to chat tags and colors:

| Permission | Purpose |
|---|---|
| `reinchat.admin` | Grants administrative access to tag and color options. |
| `reinchat.color.hex` | Allows custom hexadecimal colors. |
| `reinchat.color.<name>` | Allows use of a specific configured color preset. |
| `reinchat.bundle.<id>` | Grants the configured tags and colors in a permission bundle. |

Individual tag permissions are configurable in `tags.yml`. Their names depend on the configuration.

Players can also require additional permissions for formatting text they type in chat:

| Permission | Purpose |
|---|---|
| `reinchat.chat.legacy` | Allows legacy `&` formatting codes. |
| `reinchat.chat.hex` | Allows hexadecimal formatting in chat messages. |
| `reinchat.chat.gradient` | Allows gradient formatting in chat messages. |

These formatting permissions are separate from permissions for selecting a chat color preset.

## Applying Changes

After editing tag, color, or bundle configurations, run:

`/reinchat reload`

Check the server console for warnings if an option is missing or does not behave as expected.

## Troubleshooting

### A tag does not appear in the menu

- Confirm that the tag is configured in `tags.yml`.
- Check its individual permission requirement.
- If access is granted through a bundle, verify the bundle permission and tag ID.

### A color preset cannot be selected

- Confirm that the preset exists under `chat-colors` in `config.yml`.
- Check whether you have the corresponding `reinchat.color.<name>` permission or access through a bundle.

### A custom hexadecimal color does not work

- Confirm that the color uses the `#RRGGBB` format.
- Check that `reinchat.color.hex` is assigned, unless you have administrative access.

### A tag or color disappears after a permission change

ReinChat checks permissions when applying selected tags and colors. If a player loses access to an option, that selection may no longer be displayed or applied.

---

For related information, see [Commands](Commands), [Permissions](Permissions), and [Configuration](Configuration).