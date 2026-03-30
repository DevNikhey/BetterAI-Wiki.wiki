# Features

A detailed overview of all BetterAI features and how they work.

---

## AI Moderation

BetterAI's core feature is its AI-powered content analysis. Every chat message is sent to the AI moderation API, which classifies it across multiple harm categories.

### How It Works

1. A player sends a message in chat
2. Local filters run first (keyword, URL, caps, similarity, cooldown)
3. If the message passes local filters, it's sent to the AI API asynchronously
4. The AI analyzes the message and returns a classification
5. Based on the detected category, the configured action is taken

### Categories

| Category | Description |
|---|---|
| **Sexual** | Sexually explicit content |
| **Sexual Minor** | Sexual content involving minors |
| **Hate** | Hate speech targeting protected groups |
| **Harassment** | Bullying, insults, or targeted harassment |
| **Self Harm** | Content related to self-harm |
| **Self Harm Intention** | Expressions of intent to self-harm |
| **Self Harm Instruction** | Instructions on how to self-harm |
| **Threatening** | Threats of violence or harm |
| **Violence** | General violent content |
| **Violence Graphic** | Graphic descriptions of violence |

### Actions Per Category

Each category can have its own action:

- **IGNORE** — Allow the message through
- **WARN** — Warn the player but don't block
- **DELETE** — Block and remove the message
- **MUTE** — Block the message and mute the player
- **Custom command** — Run any console command with `{player}` and `{reason}` placeholders

> Configure actions in `settings.yml` under `Moderation.Features` or through the in-game GUI.

### Compatibility with Other Plugins

BetterAI uses a dual-priority system to work seamlessly with chat formatting plugins:

- **LOW priority**: Blocks messages that fail local filters (before formatting plugins process them)
- **MONITOR priority**: Handles AI results and admin UI (after formatting plugins have finished)

This ensures compatibility with EssentialsChat, ChatManager, LPC, and other formatting plugins.

---

## Filters

### Keyword Filter

A file-based keyword filter with advanced anti-evasion detection.

**Setup:**
- Edit `/plugins/BetterAI/keywords.txt` (one keyword per line)
- Use `#` for comments
- Prefix with `regex:` for regex patterns
- Manageable through the in-game menu

**Anti-Evasion:**
The keyword filter automatically detects evasion attempts:

| Evasion Type | Example | Detected As |
|---|---|---|
| Leet speak | `h4t3` | `hate` |
| Separators | `b.a.d` | `bad` |
| Repeated chars | `baaad` | `bad` |
| Symbol substitution | `$h!t` | `shit` |
| Combined | `h.4.t.3` | `hate` |

### URL Filter

Blocks links and URLs in chat messages.

- Configure allowed domains in `Moderation.Filter.Url.Exceptions`
- Supports exact domain matching and regex patterns
- Detects URLs with or without `http://` / `https://`

### Cooldown

Prevents message flooding/spam.

- Configure `Max_Messages` and `Time_Window` (in seconds)
- Example: Maximum 3 messages in 5 seconds
- Cooldown violations count toward auto-punishment flags

### Similarity Detection

Blocks repeated or near-identical messages.

- Configure the similarity threshold as a percentage (default: 80%)
- Compares each message to the player's previous message

### Caps Detection

Prevents excessive use of capital letters.

- Configure the caps threshold as a percentage (default: 60%)
- Messages with too many uppercase characters are blocked

---

## Auto-Punishment

BetterAI includes an escalating punishment system that automatically handles repeat offenders.

### How It Works

Every time a player's message is flagged, their **flag count** increases. When the flag count reaches certain thresholds, punishments are applied:

```
Flag 1-2:  No action (message blocked)
Flag 3:    Warning (Warn_Commands executed)
Flag 5:    Temporary mute (Temp_Mute_Commands executed)
Flag 10:   Permanent mute (Perm_Mute_Commands executed)
```

> All thresholds are configurable in `settings.yml`.

### Custom Punishment Commands

You can run any commands from the console at each threshold. Examples:

```yaml
Punish_Commands:
  Warn_Commands:
    - "tell {player} &eWarning: Your message was flagged!"
    - "discord broadcast Player {player} received a warning"
  Temp_Mute_Commands:
    - "tell {player} &cYou have been muted for 30 minutes."
    - "essentials:tempmute {player} 30m Repeated violations"
  Perm_Mute_Commands:
    - "tell {player} &4You have been permanently muted."
    - "essentials:mute {player} Excessive violations"
    - "discord broadcast Player {player} was permanently muted"
```

### Flag Persistence

- Without a database: Flags are stored in per-player YAML files
- With a database: Flags are stored in the `betterai_player_flags` table and persist across server restarts

---

## AI Chatbot

BetterAI includes an AI-powered chatbot that players can interact with using `/bai ask <question>`.

### Features

- Configurable per-player cooldown
- Custom response prefix in chat
- Customizable AI context/personality

### Customizing the Chatbot

Create `.txt` files in the `/plugins/BetterAI/chatbot/` folder. Each file can contain instructions or context that shapes the AI's behavior.

**Example file: `/plugins/BetterAI/chatbot/server-info.txt`**
```
# Lines starting with # are comments and ignored
You are a helpful assistant for the Minecraft server "MyServer".
The server IP is play.myserver.com.
The server has Survival, Creative, and Skyblock game modes.
The server uses LuckPerms for permissions.
```

All `.txt` files in the folder are combined automatically. Use `#` comments to organize your files.

---

## Sign, Book & Anvil Filtering

BetterAI extends its keyword filter to cover non-chat text inputs.

### Sign Filtering

When `Filter_Signs` is enabled:
- All text placed on signs is checked against the keyword filter
- Flagged signs are cancelled (not placed)
- Players with `betterai.bypass` skip this check

### Book Filtering

When `Filter_Books` is enabled:
- Book titles and all page content are checked against the keyword filter
- Flagged books are not saved
- Players with `betterai.bypass` skip this check

### Anvil Filtering

When `Filter_Anvils` is enabled:
- Item names set in anvils are checked against the keyword filter
- Flagged renames are cancelled
- Players with `betterai.bypass` skip this check

---

## Command Filtering

BetterAI can monitor messages sent through commands like `/msg`, `/tell`, `/me`, and `/say`.

### How It Works

1. A player runs a monitored command (e.g., `/msg Steve hello`)
2. BetterAI extracts the message portion (`hello`)
3. The message is checked against the keyword filter
4. If it passes, it's also checked by the AI moderation API

### Configuration

```yaml
Filter_Commands:
  Enabled: true
  Prefixes: ["/msg", "/tell", "/whisper", "/w", "/r", "/reply", "/me", "/say"]
```

Add or remove command prefixes as needed for your server's plugins.

---

## Trust System

The trust system reduces unnecessary API calls by recognizing well-behaved players.

### How It Works

1. A player sends messages that pass all local filters
2. Each clean message increments a consecutive clean counter
3. After reaching the configured threshold, the player is "trusted"
4. Trusted players skip the AI API check (local filters still apply)
5. If a trusted player sends a message caught by a local filter, their trust resets

### Configuration

```yaml
Moderation:
  Trust_After_Clean_Messages: 0  # Set to 0 to disable
```

> **Recommended value:** `20-50` for a good balance between API usage and security.

---

## Admin UI

When admins with the appropriate permissions are online, they see interactive buttons next to player messages in chat:

- **Delete Button** (requires `betterai.admin.deletemessage`) — Click to delete a flagged message
- **View Profile** (requires `betterai.admin.viewprofile`) — Click to view the player's moderation profile
- **Warning Icon** — Appears when a message has been flagged by the AI

These buttons are only visible to admins and don't affect other players' chat experience.
