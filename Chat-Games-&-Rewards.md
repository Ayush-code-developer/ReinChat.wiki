
# Chat Games & Rewards

ReinChat includes five configurable chat games that can run automatically at scheduled intervals.

Players compete to answer correctly before the timer expires. The first correct answer wins a reward selected from the configured reward pool.

All settings are managed through `plugins/ReinChat/chatgames.yml`.

## Getting Started

Chat games are enabled by default.

```yaml
enabled: true
interval-seconds: 300
min-players: 1
timeout-seconds: 30
hide-winning-message: false
```

| Setting | Description |
|---|---|
| `enabled` | Enables or disables automatic chat games. |
| `interval-seconds` | Time between automatically scheduled games, in seconds. |
| `min-players` | Minimum number of online players required to start a game. |
| `timeout-seconds` | Default time allowed to answer a game. |
| `hide-winning-message` | Controls whether the winning answer message is hidden from regular chat. |

Individual games can override the default timeout.

## Available Games

### 1. Unscramble

Players are given a scrambled word and must type its correct spelling.

Example:

```text
[ChatGame] Unscramble this word: REECERP
[ChatGame] You have 30s. Type the answer in chat!
```

Configuration options:

| Setting | Description |
|---|---|
| `enabled` | Enables or disables the game. |
| `weight` | Relative chance of this game being selected. |
| `timeout-seconds` | Time allowed to answer. |
| `uppercase` | Controls whether the scrambled word is displayed in uppercase. |
| `words` | List of words that can be selected. |
| `rewards` | Reward pool used by the game. |

### 2. Quick Math

Players must solve a randomly generated mathematical expression.

Example:

```text
[ChatGame] Quick Math » Solve: 12 + 8
[ChatGame] You have 20s. Type the answer in chat!
```

Configuration options:

| Setting | Description |
|---|---|
| `operators` | Available mathematical operators: `+`, `-`, `*`. |
| `min` | Minimum generated number. |
| `max` | Maximum generated number. |
| `multiply-max` | Maximum number used for multiplication. |
| `allow-negative` | Whether negative answers are allowed. |
| `timeout-seconds` | Time allowed to answer. |

### 3. Trivia

Players answer general knowledge and Minecraft-related questions.

Example:

```text
[ChatGame] Trivia » What mob explodes when it gets close to a player?
[ChatGame] You have 40s. Type the answer in chat!
```

Configuration options:

| Setting | Description |
|---|---|
| `questions` | List of questions and their accepted answers. |
| `answers` | Accepted answers for each question. |
| `case-sensitive` | Controls whether answer capitalization matters. |
| `timeout-seconds` | Time allowed to answer. |

You can add as many questions as you want:

```yaml
questions:
  - question: "What mob explodes near players?"
    answers: ["creeper"]

  - question: "What dimension contains Endermen?"
    answers: ["overworld", "the overworld"]
```

### 4. Reaction

Players must be the first to type a randomly generated character sequence.

Example:

```text
[ChatGame] Reaction » Be the first to type: aB7kP2xQ
```

Configuration options:

| Setting | Description |
|---|---|
| `length` | Number of characters in the generated sequence. |
| `characters` | Characters that can appear in the sequence. |
| `case-sensitive` | Whether capitalization must match. |
| `timeout-seconds` | Time allowed to answer. |

### 5. Fill the Blanks

Players are shown a partially hidden word and must identify the original word.

Example:

```text
[ChatGame] Fill the Blanks » Complete the word: _u_p_i_
[ChatGame] You have 30s. Type the full word in chat!
```

Configuration options:

| Setting | Description |
|---|---|
| `blank-ratio` | Proportion of letters hidden (0.1–0.8). |
| `words` | List of possible words. |
| `timeout-seconds` | Time allowed to answer. |

## Game Selection Weights

Each game has a `weight` setting.

Higher weights make a game more likely to be selected compared to other enabled games.

For example:

```yaml
games:
  unscramble:
    enabled: true
    weight: 3

  trivia:
    enabled: true
    weight: 1

  reaction:
    enabled: true
    weight: 1
```

In this example, Unscramble has three times the selection weight of either Trivia or Reaction.

A game with `enabled: false` will not be selected.

## Rewards

Every game references a reward set through its `rewards` option.

Reward sets are defined under the top-level `rewards` section.

Example:

```yaml
rewards:
  default:
    - name: "<green>5 Emeralds"
      weight: 40
      commands:
        - "give <player> emerald 5"

    - name: "<aqua>3 Diamonds"
      weight: 10
      commands:
        - "give <player> diamond 3"
```

| Setting | Description |
|---|---|
| `name` | Displayed reward name in the winner announcement. |
| `weight` | Relative probability of receiving this reward. |
| `commands` | Console commands executed when the reward is awarded. |
| `message` | Optional private message sent to the winner. |

Available placeholders:

- `<player>` — Winner's username.
- `<uuid>` — Winner's UUID.

Commands are executed by the console, allowing integration with economy and permissions plugins.

For example:

```yaml
commands:
  - "eco give <player> 250"
```

## Game Announcements

Each game has an `announce` section containing the messages displayed when it starts.

Available common placeholders:

- `<prefix>` — Configured chat game prefix.
- `<game>` — Game name.
- `<seconds>` — Time allowed to answer.

Each game also supports its own placeholders, such as `<word>`, `<question>`, and `<code>`.

Winner and timeout messages can be customized under the top-level `messages` section.

## Administrative Commands

| Command | Description |
|---|---|
| `/chatgames start` | Starts a randomly selected enabled game. |
| `/chatgames start <type>` | Starts a specific game type. |
| `/chatgames stop` | Stops the currently running game. |
| `/chatgames list` | Lists available game types. |

## Reloading Configuration

After editing `chatgames.yml`, use:

```text
/reinchat reload
```

This reloads ReinChat configuration.