# Farm Permission Flags (Premium)

Farm flags let you control what other players can and cannot do inside your farm. This is a **premium feature**.

## 🚩 Available Flags

| Flag | Controls | Default |
|------|----------|:-------:|
| `build` | Placing blocks | ❌ Denied |
| `break` | Breaking blocks | ❌ Denied |
| `use` | Using doors, buttons, levers, etc. | ❌ Denied |
| `container` | Opening chests, barrels, furnaces, etc. | ❌ Denied |
| `pvp` | PvP damage | ❌ Denied |
| `explosion` | Explosion damage/griefing | ✅ Protected |
| `mob_damage` | Mob damage to players | ✅ Protected |

**How it works:**
- All flags default to `false` (permission **denied** for non-owners)
- Setting a flag to `true` **allows** that action for all players
- The farm **owner** always has full access regardless of flag settings

## Commands

```
/farm flag                          # View all flag states for current farm
/farm flag <name> true              # Enable a permission
/farm flag <name> false             # Disable a permission
```

## Examples

Allow other players to open doors and use buttons in your farm:

```
/farm flag use true
```

Allow explosions to break blocks in your farm (disable explosion protection):

```
/farm flag explosion false
```

Allow other players to build and break in your farm:

```
/farm flag build true
/farm flag break true
```

## Bypass Permissions

Players with the following permissions can bypass flag restrictions:

| Permission | Effect |
|------------|--------|
| `mypets.bypass.flag` | Bypass ALL farm flags |
| `mypets.bypass.build` | Build in any farm |
| `mypets.bypass.chest` | Open any farm's chest |
| `mypets.bypass.ride` | Ride any pet |
| `mypets.bypass.leash` | Leash any pet |
