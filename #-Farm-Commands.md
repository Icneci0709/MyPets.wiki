# Farm Commands

## 📋 Command Quick Reference

| Command | Description | Permission |
|---------|-------------|------------|
| `/farm` | Open farm management menu | `mypets.command.farm` |
| `/farm create <name>` | Create a farm (select area first) | Same as above |
| `/farm confirm` | Confirm farm creation | Same as above |
| `/farm list` | List all your farms | Same as above |
| `/farm info [index]` | View farm details | Same as above |
| `/farm rename <name>` | Rename a farm | Same as above |
| `/farm remove [index]` | Delete a farm | `mypets.command.farm.remove` |
| `/farm tp <index>` | Teleport to a farm | Same as above |
| `/farm setspawn` | Set teleport point | `mypets.command.farm.setspawn` |
| `/farm clear` | Clear selection | Same as above |
| `/farm box` | Move chest (premium) | `mypets.command.farm.box` |
| `/farm flag` | Permission management (premium) | `mypets.command.farm.flag` |

## Usage Guide

### `/farm`

- **Premium**: Opens a clickable chat menu
- **Free**: Shows command list

### `/farm create <name>`

Create a new farm. You must first select two corners using a wooden shovel.

**Step by step:**
1. Hold a wooden shovel
2. Left-click a block → sets corner 1
3. Right-click a block → sets corner 2
4. Type `/farm create MyFarm`
5. Review the information
6. Type `/farm confirm` to complete

### `/farm confirm`

Confirm a pending farm creation. This is a safety measure to prevent accidental clicks.

### `/farm list`

Show all your farms with index numbers. Each entry has a clickable **[Teleport]** button.

### `/farm info [index]`

View detailed farm information:
- World and coordinates
- Chest (barrel) location
- Custom spawn point location
- Number of pets bound to the farm

You can also stand inside a farm and type `/farm info` to see info about the farm you're in.

### `/farm rename <name>`

Rename the farm you're currently standing in. Or specify an index: `/farm rename 2 NewName`.

### `/farm remove [index]`

Delete a farm permanently. The chest and sign will be removed. Pets bound to this farm will be rebound to another farm if available.

> ⚠️ Warning: This action cannot be undone!

### `/farm tp <index>`

Teleport to a farm's spawn point (or safe center location if no spawn point is set).

### `/farm setspawn`

Set your current standing position as the farm's teleport and resurrection point. Stand where you want the spawn point to be, then type this command.

### `/farm clear`

Clear the wooden shovel selection points.

### `/farm box` (Premium)

Reposition the farm's chest (barrel). Aim at the face of a block you want the chest to be placed on. The chest and sign will be moved to that location (must be within the farm area).

### `/farm flag` (Premium)

Manage farm permissions. See [Farm Flags](flags.md) for details.
