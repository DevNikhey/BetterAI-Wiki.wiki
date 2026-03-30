# Commands

All BetterAI commands use the base command `/betterai` (or its alias `/bai`).

---

## Command List

| Command | Permission | Description |
|---|---|---|
| `/bai` | — | Shows the help menu with all available subcommands |
| `/bai setting` | `betterai.command.setting` | Opens the global settings GUI menu |
| `/bai personal` | `betterai.command.personal` | Opens your personal admin settings menu |
| `/bai players` | `betterai.command.players` | Opens the player overview menu |
| `/bai viewprofile <player>` | `betterai.admin.viewprofile` | View a specific player's moderation profile |
| `/bai stats` | `betterai.admin.stats` | View server-wide moderation statistics |
| `/bai ask <question>` | `betterai.chatbot.ask` | Ask the AI chatbot a question |
| `/bai reload` | `betterai.command.reload` | Reload all configuration files |
| `/bai debug` | `betterai.command.debug` | Generate a debug ZIP for support tickets |

---

## Command Details

### `/bai setting`

Opens the main settings GUI where you can:
- Toggle AI moderation categories (Sexual, Hate, Harassment, etc.)
- Set actions per category (IGNORE, WARN, DELETE, MUTE)
- Manage the keyword filter list
- Toggle URL, similarity, and caps filters

### `/bai personal`

Opens your personal admin settings, including:
- Toggle whether you see moderation reports in chat
- Customize your admin notification preferences

### `/bai players`

Opens a paginated menu showing all online players with their:
- Flag count
- Mute status
- Recent messages

### `/bai viewprofile <player>`

View detailed information about a specific player:
- Total flags
- Recent flagged messages
- Mute status and reason
- Message history

### `/bai stats`

Displays server-wide moderation statistics:
- Number of online players
- Total messages this session
- Total flagged messages this session
- Total flags (persistent, from database if enabled)
- Top 10 offenders (all-time if database is enabled, otherwise online only)

### `/bai ask <question>`

Send a question to the AI chatbot. The response is shown only to you.
- Has a configurable cooldown (default: 10 seconds)
- The chatbot's behavior can be customized via files in the `chatbot/` folder

### `/bai reload`

Reloads all configuration files including:
- `settings.yml`
- `keywords.txt`
- Chatbot context files
- Localization files
- Clears the API response cache

### `/bai debug`

Generates a `debug.zip` file containing your plugin configuration (with sensitive data like MySQL passwords removed) for support tickets.

---

## Command Aliases

By default, you can use either `/betterai` or `/bai`. You can change these in `settings.yml`:

```yaml
Command_Aliases: [betterai, bai]
```
