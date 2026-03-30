# PlaceholderAPI

BetterAI integrates with [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) to provide placeholders you can use in scoreboards, TAB plugins, holograms, and more.

---

## Setup

1. Install [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) on your server
2. BetterAI automatically registers its expansion on startup
3. No additional configuration needed — you'll see `PlaceholderAPI expansion registered.` in the console

---

## Available Placeholders

| Placeholder | Description | Example Output |
|---|---|---|
| `%betterai_flags%` | The player's total flag count | `3` |
| `%betterai_is_muted%` | Whether the player is currently muted | `true` / `false` |
| `%betterai_mute_reason%` | The reason for the player's mute | `Auto-punish: repeated violations` |
| `%betterai_is_flagged%` | Whether the player's account is globally flagged | `true` / `false` |
| `%betterai_status%` | The player's moderation status | `Clean` / `Flagged` / `Muted` |
| `%betterai_messages_sent%` | Total messages sent this session | `42` |
| `%betterai_messages_flagged%` | Number of flagged messages this session | `2` |

---

## Usage Examples

### Scoreboard (using FeatherBoard, AnimatedScoreboard, etc.)

```
&7Status: &f%betterai_status%
&7Flags: &c%betterai_flags%
```

### TAB Plugin

```
%betterai_status%
```

### Chat Format

Most chat plugins support PlaceholderAPI. You can show a player's moderation status in their chat format:

```
[%betterai_status%] %player_name%: %message%
```

---

## Notes

- All placeholders are **per-player** and show data for the player the placeholder is evaluated for
- `messages_sent` and `messages_flagged` reset on server restart (session-based)
- `flags` is persistent (stored in player data or database)
- `mute_reason` returns an empty string if the player is not muted
