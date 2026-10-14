# Reserve Ammo Counter

## Overview

The Reserve Ammo Counter displays the amount of compatible ammunition remaining in the player's inventory, allowing players to keep track of their available ammunition without opening their inventory.

- **Survival Mode:** Displays the actual amount of compatible ammunition available.
- **Creative Mode:** Displays `999` reserve ammunition.
- **Compatibility:** Automatically checks for compatible ammunition in the player's inventory.

## Configuration

The Reserve Ammo Counter can only be enabled or disabled through the main mod configuration.

**Configuration file:** `config/pointblankextra-client.toml`

```toml
reserveAmmoCounter = true
```

| Value | Description |
|---|---|
| `true` | Enables the Reserve Ammo Counter. |
| `false` | Disables the Reserve Ammo Counter. |

The feature is enabled by default.