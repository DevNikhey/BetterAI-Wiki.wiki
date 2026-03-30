# Frequently Asked Questions

---

### How do I get a license key?

Join our [Discord server](https://discord.gg/4bAkyQUUXK) and open a ticket. After verifying your purchase, you'll receive a license key to enter in `settings.yml`.

---

### Does BetterAI work with chat formatting plugins?

Yes! BetterAI is designed to work seamlessly with chat formatting plugins like **EssentialsChat**, **ChatManager**, **LPC**, **DeluxeChat**, and others. It uses a dual-priority system that handles moderation without interfering with chat formatting.

---

### Does BetterAI affect server performance?

BetterAI is built for performance:
- **AI checks run asynchronously** — they never block the main server thread
- **Response caching** — identical messages are cached for 5 minutes, reducing API calls
- **Trust system** — well-behaved players can bypass AI checks entirely
- **Database writes are async** — database operations don't affect tick rate
- **HikariCP connection pooling** — efficient database connections

---

### What Minecraft versions are supported?

BetterAI supports Minecraft **1.13 and above**, including all modern versions up to 1.21.x. It works on Spigot, Paper, Purpur, and other Spigot-based server software.

---

### What Java version do I need?

Java **16** or higher is required.

---

### How do I add keywords to the filter?

**Option 1: File-based**
Edit `/plugins/BetterAI/keywords.txt` and add one keyword per line.

**Option 2: In-game**
Use `/bai setting` and navigate to the keyword management menu.

Keywords support:
- Plain text (case-insensitive matching)
- `regex:` prefix for regex patterns
- `#` comments in the file

---

### Can I use BetterAI on a BungeeCord/Velocity network?

BetterAI runs on individual Spigot/Paper servers. For networks, install it on each backend server. If you use MySQL or MariaDB, all servers can share the same database for unified statistics and flag counts.

---

### How does the trust system work?

When `Trust_After_Clean_Messages` is set to a value greater than 0:
1. Each clean message (not caught by any filter) increments a counter
2. Once the counter reaches the threshold, the player is "trusted"
3. Trusted players skip the AI API check (local filters still apply)
4. If a local filter catches a message, the player's trust resets

This significantly reduces API usage on busy servers.

---

### How do I customize punishment commands?

In `settings.yml`, under `Moderation.Punish_Commands`, you can add any commands to run at each punishment threshold. Commands run from the console, so they have full permissions.

**Example with Essentials:**
```yaml
Punish_Commands:
  Warn_Commands:
    - "tell {player} &eYou have been warned!"
  Temp_Mute_Commands:
    - "essentials:tempmute {player} 30m Auto-moderation"
  Perm_Mute_Commands:
    - "essentials:mute {player} Auto-moderation"
    - "ban {player} Excessive chat violations"
```

---

### Can players bypass the filter?

Yes, give them the `betterai.bypass` permission. This bypasses **all** filters including AI checks, keywords, URL filtering, and more. Only give this to trusted staff members.

---

### How do I set up the AI chatbot context?

Create `.txt` files in `/plugins/BetterAI/chatbot/`. Each file can contain instructions and context for the AI. Lines starting with `#` are treated as comments.

**Example:** Create `/plugins/BetterAI/chatbot/rules.txt`:
```
# Server rules context
You are a helpful assistant for MyServer.
The server rules are:
1. No griefing
2. Be respectful
3. No hacking
When players ask about rules, refer to these.
```

---

### How do I view moderation logs?

- **In-game:** Use `/bai stats` for an overview, or `/bai players` to browse individual players
- **Discord:** Set up a webhook to receive real-time alerts
- **Database:** If enabled, query the `betterai_detections` table for full history

---

### What happens when the AI API is slow or unavailable?

- Messages are **never delayed** — the AI check runs asynchronously after the message is already displayed
- A response cache reduces redundant API calls
- If the API is unreachable, the message simply passes through (local filters still apply)

---

### How do I report a bug or request a feature?

Join our [Discord server](https://discord.gg/4bAkyQUUXK) and open a ticket. Include your server version, Java version, and any relevant error logs. Use `/bai debug` to generate a debug file for the support team.

---

### Can I change the plugin language?

Yes! BetterAI includes English (`en`) and German (`de`) localizations. Change the language in `settings.yml`:

```yaml
Locale: de
```

You can also create custom translations by editing the files in `/plugins/BetterAI/localization/`.
