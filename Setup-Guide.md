# Setup Guide

This guide walks you through installing and configuring BetterAI on your Minecraft server.

---

## Step 1: Install ProtocolLib

BetterAI requires [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) to function.

1. Download the latest version of ProtocolLib
2. Place the `.jar` file in your server's `/plugins` folder
3. Restart your server

---

## Step 2: Install BetterAI

1. Place `BetterAI.jar` into your `/plugins` folder
2. Start your server — the plugin will generate its configuration files
3. Stop the server

---

## Step 3: Enter Your License Key

1. Open `/plugins/BetterAI/settings.yml`
2. Find the `Validation` section at the top:

```yaml
Validation:
  License_Key: ""
```

3. Paste your license key between the quotes
4. Save the file

> Don't have a license key? Join our [Discord](https://discord.gg/4bAkyQUUXK) and open a ticket to get one.

---

## Step 4: Configure the Plugin

Start your server again. BetterAI is now active with default settings. You can configure everything in two ways:

### Option A: In-Game GUI (Recommended)

Use the command:
```
/bai setting
```
This opens a visual menu where you can toggle filters, adjust moderation categories, and manage keywords.

### Option B: Edit `settings.yml`

Open `/plugins/BetterAI/settings.yml` and adjust settings manually. See the [Configuration](https://github.com/DevNikhey/BetterAI-Wiki/wiki/Configuration) page for a full breakdown.

---

## Step 5: Set Up Keywords (Optional)

BetterAI supports a custom keyword filter loaded from a text file:

1. Open `/plugins/BetterAI/keywords.txt`
2. Add one keyword per line
3. Use `#` for comments
4. Prefix with `regex:` for regex patterns

**Example `keywords.txt`:**
```
# Blocked words
badword
anotherbadword

# Regex pattern example
regex:b[a@]dw[o0]rd
```

Keywords are also manageable through the in-game menu (`/bai setting`).

---

## Step 6: Set Up Discord Webhook (Optional)

To receive moderation alerts in a Discord channel:

1. In Discord, go to **Channel Settings > Integrations > Webhooks**
2. Create a new webhook and copy the URL
3. In `settings.yml`, paste the URL:

```yaml
Webhook:
  Admin: "https://discord.com/api/webhooks/your-webhook-url"
```

4. Make sure reporting is enabled:

```yaml
Moderation:
  Options:
    Report_To_Webhook: true
```

See the [Discord Webhook](https://github.com/DevNikhey/BetterAI-Wiki/wiki/Discord-Webhook) page for more details.

---

## Step 7: Set Up Database (Optional)

By default, BetterAI stores data in per-player YAML files. For larger servers, you can enable database storage:

```yaml
Database:
  Enabled: true
  Type: SQLITE  # or MYSQL, MARIADB
```

See the [Database](https://github.com/DevNikhey/BetterAI-Wiki/wiki/Database) page for full setup instructions.

---

## Step 8: Configure the AI Chatbot (Optional)

BetterAI includes an AI chatbot that players can interact with:

```yaml
Chatbot:
  Enabled: true
  Cooldown: 10
  Response_Prefix: "&8[&bAI&8]&7 "
```

You can customize the chatbot's behavior by adding `.txt` files to the `/plugins/BetterAI/chatbot/` folder. Each file can contain context/instructions that shape how the AI responds.

---

## Verify Everything Works

1. Join your server
2. Type a test message in chat — you should see admin UI buttons if you have the `betterai.admin.deletemessage` permission
3. Run `/bai stats` to see the statistics panel
4. Run `/bai ask Hello!` to test the chatbot

---

## Next Steps

- [Commands](https://github.com/DevNikhey/BetterAI-Wiki/wiki/Commands) — Full list of commands
- [Permissions](https://github.com/DevNikhey/BetterAI-Wiki/wiki/Permissions) — All permission nodes
- [Configuration](https://github.com/DevNikhey/BetterAI-Wiki/wiki/Configuration) — Detailed settings reference
- [Features](https://github.com/DevNikhey/BetterAI-Wiki/wiki/Features) — In-depth feature explanations
