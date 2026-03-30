# Discord Webhook

BetterAI can send rich embed notifications to a Discord channel whenever a message is flagged.

---

## Setup

1. In your Discord server, go to the channel where you want alerts
2. Click **Edit Channel** (gear icon) > **Integrations** > **Webhooks**
3. Click **New Webhook** and give it a name (e.g., "BetterAI")
4. Click **Copy Webhook URL**
5. In `settings.yml`, paste the URL:

```yaml
Webhook:
  Admin: "https://discord.com/api/webhooks/your-webhook-url-here"
```

6. Make sure webhook reporting is enabled:

```yaml
Moderation:
  Options:
    Report_To_Webhook: true
```

7. Reload the plugin with `/bai reload`

---

## What Gets Sent

Each flagged message generates a Discord embed with the following information:

| Field | Description |
|---|---|
| **Blocked Message** | The message that was blocked |
| **Player** | The player's name |
| **Detection Type** | What triggered the flag (e.g., MESSAGE, KEYWORD, URL) |
| **Total Flags** | The player's total flag count |
| **Player Avatar** | Thumbnail showing the player's Minecraft head |
| **Timestamp** | When the detection occurred |

---

## Color Coding

Embeds are color-coded by severity:

| Detection Type | Color |
|---|---|
| **MESSAGE** (AI detection) | Red |
| **KEYWORD** | Orange |
| **URL** | Amber |
| **CAPS** / **SIMILARITY** | Yellow |
| **SIGN** / **BOOK** / **ANVIL** | Purple |

---

## Example

When a message is flagged, the Discord webhook receives an embed that looks like this:

```
┌─────────────────────────────────┐
│  Message Blocked                │
│                                 │
│  Blocked Message                │
│  ┌───────────────────────────┐  │
│  │ the flagged message here  │  │
│  └───────────────────────────┘  │
│                                 │
│  Player        Detection Type   │
│  Steve         MESSAGE          │
│                                 │
│  Total Flags                    │
│  5                              │
│                                 │
│  BetterAI Moderation • Today    │
└─────────────────────────────────┘
```

---

## Notes

- The webhook URL must be a valid Discord webhook URL
- If the webhook URL is empty or invalid, an error message will be logged to the console
- Player avatars are fetched from [mc-heads.net](https://mc-heads.net)
- Webhook calls are made asynchronously and don't affect server performance
