# Servers

Host Minecraft servers directly from Kaizen Launcher.

## Creating a Server

1. Go to **Instances** page
2. Click **New Instance**
3. Select **Server** as type
4. Choose server software:

| Software | Description | Best For |
|----------|-------------|----------|
| **Paper** | High-performance | Most servers |
| **Purpur** | Extra features | Customization |
| **Folia** | Multi-threaded | Large servers |
| **Pufferfish** | Optimized | Performance |
| **Fabric** | Modded | Fabric mods |
| **Forge** | Modded | Forge mods |

5. Select Minecraft version
6. Name your server
7. Click **Create**

## Server Configuration

### Settings Tab

- **Memory**: Allocate 4GB+ for servers
- **Java**: Use Java 21 for best performance
- **JVM Arguments**: Server-optimized templates available

### Server Properties

Edit `server.properties` directly:
- **Server Port**: Default 25565
- **Max Players**: Player limit
- **Difficulty**: Game difficulty
- **Game Mode**: Survival, Creative, etc.
- **MOTD**: Server description

## Running the Server

### Start/Stop

1. Click **Install** to download files
2. Click **Start** to run the server
3. Green indicator shows running status
4. Click **Stop** to shut down gracefully

### Console Tab

Real-time server management:
- View server output
- Send commands
- See player activity

### Server Commands

Type commands in the console input:
```
/op playername
/whitelist add playername
/gamemode creative playername
/stop
```

## Server Statistics

Monitor your server in real-time:

| Stat | Description |
|------|-------------|
| **Players** | Current/Max players |
| **TPS** | Ticks per second (20 = good) |
| **Memory** | RAM usage |
| **CPU** | Processor usage |
| **Uptime** | Time since start |

## Port Forwarding

### Without Port Forwarding: Tunnels

Share your server without router configuration:

#### Playit.gg (Recommended)
1. Go to **Tunnel** tab
2. Select **Playit**
3. Click **Install Agent**
4. Enable tunnel
5. Share the generated address

#### Cloudflare Tunnel
- Requires Cloudflare account
- Zero Trust network access
- Very reliable

#### Ngrok
- Requires Ngrok account
- Custom domains available
- Good for temporary servers

#### Bore
- No account needed
- Simple CLI tool
- Lightweight

### Tunnel Settings

- **Auto-Start**: Start tunnel with server
- **Target Port**: Usually 25565
- **URL Persistence**: Keeps URL after restart

## Plugins (Paper/Purpur)

### Installing Plugins

1. Go to **Plugins** tab
2. Browse available plugins
3. Click **Install**
4. Restart server to load

### Managing Plugins

- Enable/disable plugins
- Delete unwanted plugins
- Check for updates

## World Management

### Worlds Tab

- View all server worlds
- Create backups
- Restore from backup
- Delete worlds

### Auto-Backup

Enable in Settings:
- Backup before server start
- Manual backup anytime
- Cloud sync available

## Proxy Servers

### Creating a Proxy

1. Select **Proxy** as instance type
2. Choose proxy software:
   - **Velocity** (recommended)
   - **BungeeCord**
   - **Waterfall**

### Proxy Configuration

Edit config files in **Config** tab:
- Server connections
- Forwarding modes
- Player limits

## Troubleshooting

### Server Won't Start
1. Check Java is installed
2. Verify port isn't in use
3. Check memory allocation
4. Look at logs for errors

### Players Can't Connect
1. Verify server is running
2. Check firewall settings
3. Use tunnel if behind NAT
4. Verify correct address/port

### Performance Issues
1. Allocate more RAM
2. Use Paper/Purpur
3. Install optimization plugins
4. Reduce view distance

---

*See also: [Instances](Instances) | [Cloud Storage](Cloud-Storage)*
