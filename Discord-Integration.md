# Discord Integration

Show your Minecraft activity on Discord and receive server notifications.

## Rich Presence

### What is Rich Presence?

Rich Presence displays your Minecraft activity in Discord:
- What instance you're playing
- Minecraft version and modloader
- Time played
- Server status (when hosting)

### Enabling Rich Presence

1. Go to **Settings** > **Discord**
2. Enable **Rich Presence**
3. Configure display options

### Display Options

| Option | Description |
|--------|-------------|
| **Show Instance Name** | Display current instance |
| **Show Version** | Show Minecraft version |
| **Show Modloader** | Show Fabric/Forge/etc |
| **Show Playtime** | Display elapsed time |

### Activity States

| State | When Active |
|-------|-------------|
| **Idle** | Launcher open, no game |
| **Playing** | Client instance running |
| **Hosting** | Server instance running |

### Requirements

For Rich Presence to work:

1. **Discord must be running** - Start Discord before the launcher
2. **Activity Status enabled** - In Discord Settings:
   - Go to Activity Privacy
   - Enable "Share your activity status"

### Discord Developer Portal

If you want custom Rich Presence:
1. Create app at discord.com/developers
2. Upload assets (icons)
3. Replace Application ID in config

## Webhooks

### What are Webhooks?

Webhooks send notifications to a Discord channel:
- Server started/stopped
- Players joining/leaving
- Backups created

### Setting Up Webhooks

1. In Discord, go to channel settings
2. Click **Integrations** > **Webhooks**
3. Create new webhook
4. Copy webhook URL

### Configuring in Launcher

1. Go to **Settings** > **Discord**
2. Enable **Webhooks**
3. Paste webhook URL
4. Select events to notify

### Webhook Events

| Event | Description |
|-------|-------------|
| **Server Started** | Server comes online |
| **Server Stopped** | Server shuts down |
| **Player Joined** | Player connects |
| **Player Left** | Player disconnects |
| **Backup Created** | World backup made |

### Notification Format

Webhooks send rich embeds:

```
🟢 Server Started
━━━━━━━━━━━━━━━━
Instance: SMP Server
Version: 1.20.1 (Paper)
━━━━━━━━━━━━━━━━
Kaizen Launcher • Today at 14:30
```

### Per-Instance Webhooks

Override global webhook for specific servers:

1. Open server instance
2. Go to **Settings** tab
3. Configure **Discord Webhook**
4. Enter different webhook URL

This is useful for:
- Different servers in different channels
- Different notification settings per server

## Troubleshooting

### Rich Presence Not Showing

1. **Discord not running** - Start Discord first
2. **Activity Status disabled** - Check Discord settings
3. **Wrong visibility** - Set status to "Online" not "Invisible"
4. **App restarted** - RPC needs fresh connection

### Webhooks Not Sending

1. **Webhook URL invalid** - Regenerate webhook
2. **Channel deleted** - Create new webhook
3. **Events disabled** - Check event toggles
4. **Server not running** - Player events need server

### Testing

Use the test buttons in Settings:
- **Test RPC** - Sends test activity to Discord
- **Test Webhook** - Sends test message to channel

---

*See also: [Servers](Servers) | [Settings](Features#settings)*
