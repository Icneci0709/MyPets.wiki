# Pet System Overview

MyPets lets you tame, manage, and protect a wide variety of animals. Once tamed, pets are automatically registered and saved to your account.

## 🐴 Supported Animals

| Adapter | Animals |
|---------|---------|
| HorseAdapter | Horse · Donkey · Mule · Skeleton Horse · Zombie Horse |
| LlamaAdapter | Llama · Trader Llama |
| CamelAdapter | Camel |
| StriderAdapter | Strider |
| SmallPetAdapter | Cat · Wolf · Parrot · Armadillo (1.20.5+) |

## 📋 Automatic Registration

The following actions will automatically register an animal as your pet:

- **Taming** tameable animals (horse, cat, wolf, parrot, etc.)
- **Riding** a camel / strider / llama for the first time
- **Feeding** a camel a cactus

Once registered, your pet is saved to your data file and will be there even after you log off.

## 🥚 Sealing System

Sealing allows you to turn a pet into a spawn egg, preserving all of its attributes.

| Feature | Free | Premium |
|---------|:----:|:-------:|
| Seal pet into egg | ❌ | ✅ `/pet capture` |
| Release egg | ✅ Own eggs only | ✅ Can transfer to new owner |

### How to Seal

Look at a **sitting** cat/wolf/parrot, or while **riding** a mount, type:

```
/pet capture
```

The sealed egg preserves everything:
- Name, type, owner
- Health, speed, jump height
- Color, pattern, armor (horses)
- Collar color (wolf), carpet color (llama), cat type, parrot variant
- And more!

### How to Release

Hold the sealed egg in your hand and **right-click**. The pet will spawn with all its saved attributes.

> 💡 **Tip:** Premium players can release eggs belonging to other players, transferring ownership to themselves.

## 💀 Death & Resurrection

- **Farm-bound pets**: Respawn at the farm 60 seconds after death with 1 HP
- **Unbound pets**: Die permanently — no way to bring them back!
- **Farm healing** (premium): Pets inside the farm regain 1 HP every 2 seconds

> ⚠️ **Important:** Always bind your pets to a farm to prevent permanent death!

## 🔗 Farm Binding

When you tame a pet, it is **automatically bound** to your first farm. You can check the bound farm using `/pet info`.

- Premium users can change the bound farm with `/pet setfarm <index>`
- When a farm is deleted, its pets are automatically rebound to another farm
- Without a farm binding, pets will **die permanently**

## 👥 Ride Sharing (Premium)

Allow other players to ride your pets:

```
/pet share add <player>      # Grant ride permission
/pet share remove <player>   # Revoke ride permission
/pet share                   # View shared players
```

## 🛡️ Ride Protection

Only the owner and shared players can ride your pets. Unauthorized players will be dismounted immediately.
