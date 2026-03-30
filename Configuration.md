# Configuration

Complete reference for the `settings.yml` configuration file located at `/plugins/BetterAI/settings.yml`.

---

## Validation

```yaml
Validation:
  License_Key: ""
```

| Key | Description |
|---|---|
| `License_Key` | Your BetterAI license key. Get one from our [Discord](https://discord.gg/4bAkyQUUXK). |

---

## Webhook

```yaml
Webhook:
  Admin: ""
```

| Key | Description |
|---|---|
| `Admin` | Discord webhook URL for receiving moderation alerts. Leave empty to disable. |

See the [Discord Webhook](https://github.com/DevNikhey/BetterAI-Wiki/wiki/Discord-Webhook) page for setup instructions.

---

## Moderation

### Options

```yaml
Moderation:
  Options:
    Delete_Button: true
    View_Button: true
    Report_To_Admins: true
    Report_To_Webhook: true
```

| Key | Description |
|---|---|
| `Delete_Button` | Show a clickable delete button next to messages for admins |
| `View_Button` | Show a clickable profile button next to messages for admins |
| `Report_To_Admins` | Send flagged message notifications to online admins |
| `Report_To_Webhook` | Send flagged message notifications to the Discord webhook |

### Features (AI Categories)

```yaml
  Features:
    Sexual: DELETE
    Sexual_Minor: MUTE
    Hate: DELETE
    Harassment: DELETE
    Self_Harm: DELETE
    Self_Harm_Intention: DELETE
    Self_Harm_Instruction: DELETE
    Threatening: DELETE
    Violence: WARN
    Violence_Graphic: DELETE
```

Each category can be set to one of the following actions:

| Action | Behavior |
|---|---|
| `IGNORE` | Do nothing — message is allowed through |
| `WARN` | Warn the player but allow the message |
| `DELETE` | Block and delete the message |
| `MUTE` | Block the message and temporarily mute the player |
| *Custom command* | Any other value is treated as a console command (supports `{player}` and `{reason}` placeholders) |

> These actions can also be changed in-game through the settings GUI (`/bai setting`).

### Trust System

```yaml
  Trust_After_Clean_Messages: 0
```

| Key | Description |
|---|---|
| `Trust_After_Clean_Messages` | After this many consecutive clean messages, the player bypasses AI checks (local filters still apply). Set to `0` to disable. |

This feature reduces API calls for well-behaved players. If a trusted player sends a flagged message (caught by local filters), their trust resets.

### Command Filtering

```yaml
  Filter_Commands:
    Enabled: true
    Prefixes: ["/msg", "/tell", "/whisper", "/w", "/r", "/reply", "/me", "/say"]
```

| Key | Description |
|---|---|
| `Enabled` | Enable/disable filtering of messages sent through commands |
| `Prefixes` | List of command prefixes to monitor. The text after the command (and target player, if applicable) is checked against all filters. |

### Sign, Book & Anvil Filtering

```yaml
  Filter_Signs: true
  Filter_Books: true
  Filter_Anvils: true
```

When enabled, text placed on signs, written in books, and item names set in anvils are checked against the keyword filter.

### Punishment Commands

```yaml
  Punish_Commands:
    Warn_Commands:
      - "tell {player} &eWarning: Your message was flagged for: {reason}"
    Temp_Mute_Commands:
      - "tell {player} &cYou have been temporarily muted for repeated violations."
    Perm_Mute_Commands:
      - "tell {player} &4You have been permanently muted for excessive violations."
```

Commands executed from the **server console** when auto-punishment thresholds are reached.

**Available placeholders:**
- `{player}` — The player's name
- `{reason}` — The reason for the punishment

> You can add multiple commands per threshold. For example, to also notify Discord or run a ban command from another plugin.

### Auto-Punishment

```yaml
  Auto_Punish:
    Enabled: true
    Warn_At: 3
    Temp_Mute_At: 5
    Temp_Mute_Duration: 30
    Perm_Mute_At: 10
```

| Key | Description |
|---|---|
| `Enabled` | Enable/disable automatic escalating punishments |
| `Warn_At` | Number of flags before the player is warned (runs `Warn_Commands`) |
| `Temp_Mute_At` | Number of flags before the player is temporarily muted (runs `Temp_Mute_Commands`) |
| `Temp_Mute_Duration` | Duration of the temp mute in **minutes** |
| `Perm_Mute_At` | Number of flags before the player is permanently muted (runs `Perm_Mute_Commands`) |

---

## Filters

### URL Filter

```yaml
  Filter:
    Url:
      Enabled: true
      Exceptions: []
```

| Key | Description |
|---|---|
| `Enabled` | Enable/disable URL filtering |
| `Exceptions` | List of allowed domains. Supports `regex:` prefix for regex patterns. |

**Example:**
```yaml
Exceptions:
  - "youtube.com"
  - "discord.gg"
  - "regex:.*\\.trusted\\.org"
```

### Keyword Filter

```yaml
    Keyword:
      Enabled: true
```

Keywords are loaded from the `/plugins/BetterAI/keywords.txt` file. See the [Setup Guide](https://github.com/DevNikhey/BetterAI-Wiki/wiki/Setup-Guide#step-5-set-up-keywords-optional) for format details.

The keyword filter includes **anti-evasion detection** that automatically handles:
- **Leet speak**: `4` = `a`, `3` = `e`, `0` = `o`, `1`/`!` = `i`, `$`/`5` = `s`, `7` = `t`, `8` = `b`, `9` = `g`, `@` = `a`, `ph` = `f`
- **Separator insertion**: Dots, dashes, spaces, and special characters between letters are stripped
- **Character repetition**: `baaad` is normalized to `bad`

### Cooldown

```yaml
    Cooldown:
      Enabled: true
      Max_Messages: 3
      Time_Window: 5
```

| Key | Description |
|---|---|
| `Enabled` | Enable/disable message cooldown |
| `Max_Messages` | Maximum messages a player can send within the time window |
| `Time_Window` | Time window in **seconds** |

### Similarity

```yaml
    Similarity:
      Enabled: true
      Percentage: 80
```

| Key | Description |
|---|---|
| `Enabled` | Enable/disable similarity detection |
| `Percentage` | How similar a message must be to the previous one to be blocked (0-100) |

### Caps

```yaml
    Caps:
      Enabled: true
      Percentage: 60
```

| Key | Description |
|---|---|
| `Enabled` | Enable/disable caps filtering |
| `Percentage` | What percentage of the message must be uppercase to be blocked (0-100) |

---

## Database

```yaml
Database:
  Enabled: false
  Type: SQLITE
  File: "betterai.db"
  Host: "localhost"
  Port: 3306
  Database: "betterai"
  Username: "root"
  Password: ""
```

See the [Database](https://github.com/DevNikhey/BetterAI-Wiki/wiki/Database) page for full setup instructions.

---

## Chatbot

```yaml
Chatbot:
  Enabled: true
  Endpoint: "https://api.nikhey.vip/betterai/chat"
  Cooldown: 10
  Response_Prefix: "&8[&bAI&8]&7 "
  Model: "gpt-3.5-turbo"
```

| Key | Description |
|---|---|
| `Enabled` | Enable/disable the AI chatbot |
| `Endpoint` | API endpoint for the chatbot (default uses BetterAI's API) |
| `Cooldown` | Cooldown in seconds between uses per player |
| `Response_Prefix` | Chat prefix shown before the AI's response |
| `Model` | AI model to use (if supported by endpoint) |

You can customize the chatbot's knowledge by creating `.txt` files in `/plugins/BetterAI/chatbot/`. All files are combined into a single context that shapes the AI's responses.

---

## Other Settings

```yaml
Command_Aliases: [betterai, bai]
Locale: en
Prefix: "&8[&8BetterAI&8]&7 "
Log_Lag_Over_Milis: 100
Debug: []
```

| Key | Description |
|---|---|
| `Command_Aliases` | Command aliases for the main plugin command |
| `Locale` | Language file to use (`en` for English, `de` for German) |
| `Prefix` | Chat prefix shown before plugin messages |
| `Log_Lag_Over_Milis` | Log warnings for operations taking longer than this (ms). Set to `-1` to disable. |
| `Debug` | Debug sections to enable (for support purposes only) |
