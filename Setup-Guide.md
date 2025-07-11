# ⚙️ BetterAI - Setup Guide

Welcome to the setup guide for **BetterAI**. This page explains the `settings.yml` file and how to get your plugin running quickly and securely.

---

## ✅ Quick Setup Steps

1. **Install [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/)**
2. **Get a License Key** from our [Discord server](https://discord.gg/4bAkyQUUXK)
3. **Place the plugin JAR** in your `/plugins` folder
4. **Start your server**
5. **Enter your License Key** in the `settings.yml` file
6. **Restart your server**

---

## 📄 Managing Settings

The main configuration file is located at:  
`/plugins/BetterAI/settings.yml`

To make setup even easier, use the in-game GUI with:

```
/ai setting
```

This GUI allows you to enable/disable moderation filters and adjust behavior in real-time.

---

## 🧾 Explanation of `settings.yml`

### 🔐 Validation

```yaml
Validation:
  License_Key: ""
```

- **License_Key**: Insert the license key you received from our Discord server after verifying your purchase.

---

### 🔔 Webhook

```yaml
Webhook:
  Admin: ""
```

- **Admin**: Insert a Discord webhook URL to receive moderation logs and AI alerts.

---

### 🛡️ Moderation

These settings control what content is filtered and how players interact with messages.

```yaml
Moderation:
  Options:
    Delete_Button: true
    View_Button: true
    Report_To_Admins: true
    Report_To_Webhook: true
  Features:
    Sexual: true
    Sexual_Minor: true
    Hate: true
    Harassment: true
    Self_Harm: true
    Self_Harm_Intention: true
    Self_Harm_Instruction: true
    Threatening: true
    Violence: true
    Violence_Graphic: true
  Filter:
    Url:
      Enabled: true
      Exceptions: []
    Keyword:
      Enabled: true
      List: ["regex:^.*\\.trusted\\.org$", "nikhey.vip"]
    Similarity:
      Enabled: true
      Percentage: 80
    Caps:
      Enabled: true
      Percentage: 60
```

Each section enables or disables specific moderation checks like filtering links, detecting hate speech, and controlling the use of capital letters.

---

### 📅 Date & Location Formatting

```yaml
Date_Format: "dd.MM.yyyy HH:mm:ss"
Date_Format_Short: "dd.MM.yyyy HH:mm"
Date_Format_Month: "dd.MM HH:mm"
Location_Format: "{world} {x}, {y}, {z}"
```

These control how timestamps and coordinates are displayed in messages.

---

### 📦 Commands

```yaml
Command_Aliases: [betterai, bai]
```

These are aliases to call the plugin with.

---

### 🌍 Localization

```yaml
Locale: en
```

Set your preferred language.

---

### 🖊️ Chat Prefix

```yaml
Prefix: "&8[&8$BetterAI&8]&7 "
```

Customize the message prefix shown in chat or logs.

---

### 🐢 Lag Logger

```yaml
Log_Lag_Over_Milis: 100
```

Logs processes that take longer than 100ms. Set to -1 to disable.

---

### 🪛 Debugging

```yaml
Debug: []
```

Enable specific debug sections if needed for support.

---

### 🚫 Do Not Touch

```yaml
Version: 1
```

Do not modify this unless instructed by support.

