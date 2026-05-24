# Farm System Overview

## 🌾 What is a Farm?

A farm is your **private land area** in the Minecraft world. Farms serve many purposes:

- **Bind pets** — Pets bound to a farm will respawn there after death
- **Store sealed eggs** — Each farm comes with a protective chest (barrel)
- **Custom spawn point** — Set a teleport and resurrection point
- **Manage permissions** — Control what other players can do in your farm (premium)

## 📦 Farm Structure

When you create a farm, the following structures are automatically generated:

- **Chest (Barrel)** — Used for storing sealed pet eggs. It's **protected** and cannot be broken by other players
- **Info Sign** — Shows the farm number, name, and owner

The chest is placed at the center of your selected area, and a sign is placed nearby.

## 🏗️ How to Create a Farm

Creating a farm is easy! Just follow these steps:

1. **Select the area**: Hold a wooden shovel. **Left-click** a block to set corner 1, **right-click** a block to set corner 2
2. **Name your farm**: Type `/farm create <name>`
3. **Confirm**: Review the info, then type `/farm confirm`

> 💡 **Tip:** Choose a flat area for best results, so the chest and sign can be placed properly.

## 📊 Size Limits

| Dimension | Free | Premium |
|-----------|:----:|:-------:|
| Number of farms | 1 | 3 (configurable) |
| X-axis size | 20 blocks | 100 blocks |
| Y-axis size (height) | 20 blocks | 50 blocks |
| Z-axis size | 20 blocks | 100 blocks |
| Pets per farm | 5 | 10 (configurable) |

## 🧺 The Chest (Insurance Box)

### Free Version
- A regular barrel you can open directly
- Items drop when farm is deleted
- When pet limit is exceeded, new pets are converted to eggs and stored in the chest

### Premium Version
- Right-click the barrel to open a **54-slot GUI** with pagination
- Pages can hold unlimited items
- Items are preserved when the farm is deleted (migrated to the next farm)

## 🎯 Teleport Point

- Set a custom teleport point with `/farm setspawn`
- Affects where `/farm tp` sends you and where pets respawn
- If no custom point is set, the farm center is used

## ❤️ Farm Healing (Premium)

When enabled, all pets inside the farm regain 1 HP every 2 seconds. This keeps your pets healthy and ready for adventure!
