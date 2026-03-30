# Permissions

All BetterAI permissions and what they control.

---

## Permission List

| Permission | Description |
|---|---|
| `betterai.bypass` | Bypass **all** moderation filters (AI, keywords, URL, caps, similarity, cooldown, signs, books, anvils, commands) |
| `betterai.admin.viewReport` | Receive moderation reports/notifications in chat when messages are flagged |
| `betterai.admin.deletemessage` | See and use the delete button next to player messages in chat |
| `betterai.admin.viewprofile` | See and use the view profile button next to player messages in chat |
| `betterai.admin.stats` | Use the `/bai stats` command to view moderation statistics |
| `betterai.chatbot.ask` | Use the `/bai ask` command to interact with the AI chatbot |
| `betterai.command.setting` | Use the `/bai setting` command to open the global settings menu |
| `betterai.command.personal` | Use the `/bai personal` command to open personal admin settings |
| `betterai.command.players` | Use the `/bai players` command to open the player overview |
| `betterai.command.reload` | Use the `/bai reload` command to reload configuration |
| `betterai.command.debug` | Use the `/bai debug` command to generate debug files |

---

## Recommended Setup

### For Administrators / Moderators

Give your staff members these permissions:

```
betterai.admin.viewReport
betterai.admin.deletemessage
betterai.admin.viewprofile
betterai.admin.stats
betterai.command.setting
betterai.command.personal
betterai.command.players
betterai.command.reload
```

Or use a wildcard if your permission plugin supports it:
```
betterai.admin.*
betterai.command.*
```

### For Regular Players

Players don't need any BetterAI permissions. All moderation happens automatically.

If you want players to use the AI chatbot:
```
betterai.chatbot.ask
```

### Bypass Permission

The `betterai.bypass` permission is a **master bypass** that skips all checks:
- AI content analysis
- Keyword filtering
- URL filtering
- Caps and similarity detection
- Cooldown enforcement
- Sign, book, and anvil filtering
- Command message filtering (`/msg`, `/tell`, etc.)

> **Tip:** Only give `betterai.bypass` to trusted staff members. Do not give it to regular players.

---

## LuckPerms Examples

```bash
# Give a group all admin permissions
/lp group admin permission set betterai.admin.* true
/lp group admin permission set betterai.command.* true

# Let all players use the chatbot
/lp group default permission set betterai.chatbot.ask true

# Give a specific player bypass
/lp user Steve permission set betterai.bypass true
```
