# Instances

Instances are isolated Minecraft installations. Each instance has its own mods, worlds, and settings.

## Instance Types

| Type | Description | Use Case |
|------|-------------|----------|
| **Client** | Playable game | Single-player or joining servers |
| **Server** | Dedicated server | Hosting for others to join |
| **Proxy** | Network proxy | Connecting multiple servers |

## Creating an Instance

1. Go to **Instances** page
2. Click **New Instance** button
3. Fill in the details:

### Basic Settings
- **Name**: Give your instance a recognizable name
- **Type**: Client, Server, or Proxy
- **Minecraft Version**: Select the version to play

### Modloader (Optional)
Choose a modloader if you want to use mods:

| Loader | Best For |
|--------|----------|
| **Fabric** | Modern mods, performance |
| **Quilt** | Fabric alternative |
| **Forge** | Classic mods, large modpacks |
| **NeoForge** | Modern Forge (1.20.1+) |

### Server Software (Servers Only)
| Software | Description |
|----------|-------------|
| **Paper** | Fast, plugin support |
| **Purpur** | Paper with extras |
| **Folia** | Multi-threaded |
| **Pufferfish** | Optimized |

4. Click **Create**

## Instance Settings

Open an instance and go to the **Settings** tab:

### Memory
- **Minimum RAM (Xms)**: Starting memory
- **Maximum RAM (Xmx)**: Maximum memory
- Recommendations based on mods and system

### Java
- Select which Java version to use
- Install Java 21 if needed

### JVM Arguments
Custom Java arguments for optimization:
- Pre-configured templates available
- Optimized for different loaders

### Auto-Backup
- Enable automatic world backups
- Backup before each launch

## View Modes

Switch between views on the Instances page:

- **Grid**: Large cards with details
- **List**: Compact rows with actions
- **Compact**: Maximum density

## Instance Actions

| Action | Description |
|--------|-------------|
| **Install** | Download game files |
| **Play/Start** | Launch the instance |
| **Stop** | Stop running instance |
| **Delete** | Remove instance and files |

## Customization

### Custom Icon
1. Open instance settings
2. Enter icon URL or select file
3. Icon appears in instance list

### Favorites
- Click the star to favorite
- Favorites appear first in list

## Instance Tabs

Each instance has multiple tabs:

- **Settings**: Configuration
- **Mods/Plugins**: Manage addons
- **Browse**: Find new content
- **Worlds**: World management
- **Logs**: View log files
- **Config**: Edit config files
- **Console**: Server console (servers only)
- **Tunnel**: Port forwarding (servers only)

---

*See also: [Mods](Mods) | [Servers](Servers)*
