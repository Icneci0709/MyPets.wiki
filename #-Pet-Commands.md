# Pet Commands

## 📋 Command Quick Reference

| Command | Description | Permission |
|---------|-------------|------------|
| `/pet` | Open pet management menu | `mypets.command.pet` |
| `/pet list` | List all your pets | Same as above |
| `/pet info [index]` | View pet details | Same as above |
| `/pet rename <name>` | Rename a pet | Same as above |
| `/pet summon <index>` | Summon pet to your side | Same as above |
| `/pet recall <index>` | Send pet back to its farm | Same as above |
| `/pet kill [index]` | Execute a pet | `mypets.command.pet.kill` |
| `/pet release [index]` | Release a pet to the wild | `mypets.command.pet.release` |
| `/pet capture` | Seal pet into an egg (premium) | `mypets.command.pet.capture` |
| `/pet setfarm <index>` | Change bound farm (premium) | `mypets.command.pet.setfarm` |
| `/pet share add/remove` | Manage ride sharing (premium) | `mypets.command.pet.share` |

## Usage Guide

### `/pet`

- **Premium**: Opens a clickable chat menu with buttons
- **Free**: Shows a list of available commands

### `/pet list`

Shows all your registered pets with:
- Index number, name, type
- Alive/dead status
- Clickable **[Summon]** and **[Recall]** buttons (premium)

### `/pet info [index]`

View detailed information about a pet:
- Name, type, health
- Bound farm name (or "None")
- Alive/dead status

You can also look at a pet and use `/pet info` directly.

### `/pet rename <name>`

Give your pet a new name. You can target a pet by looking at it, riding it, or providing an index.

### `/pet summon <index>`

Teleport a pet to your current location. The pet must be alive.

### `/pet recall <index>`

Send a pet back to its bound farm. The pet must be alive and bound to a farm.

### `/pet kill [index]`

Permanently kill a pet. If the pet is bound to a farm, its data is removed and it cannot respawn. Use with caution!

### `/pet release [index]`

Release a pet into the wild. The pet will become untamed and free.

### `/pet capture` (Premium)

Seal a pet into a spawn egg. Requirements:
- Looking at a **sitting** cat, wolf, or parrot
- OR riding a mount (horse, camel, llama, strider)

### `/pet setfarm <index>` (Premium)

Manually change which farm a pet is bound to. Useful when you have multiple farms and want to organize your pets.

### `/pet share` (Premium)

While riding a mount, manage ride sharing:
- `add <player>` — Grant ride permission
- `remove <player>` — Revoke ride permission
- No arguments — View current shared players
