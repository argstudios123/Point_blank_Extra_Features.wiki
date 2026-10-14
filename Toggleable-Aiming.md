# Toggleable Aiming

## Overview

Toggleable Aiming is a feature in Point Blank Extra Features that allows players to toggle aiming on and off instead of having to hold the aim button continuously.

When enabled, players can press the aim button once to enter aiming mode and press it again to stop aiming.

This feature can be enabled or disabled individually through the weapon's JSON configuration.

## Configuration

Toggleable Aiming is configured through the weapon's JSON file.

To enable or disable the feature, use the `toggle_aiming` option. make sure to put this on top of your gun.json file

### Example

```json
{
  "toggle_aiming": true
}
```

### Options

| Value | Description |
|---|---|
| `true` | Enables Toggleable Aiming for the weapon. |
| `false` | Disables Toggleable Aiming for the weapon. |

## How It Works

1. Enable Toggleable Aiming in the weapon's JSON configuration.
2. Equip the any weapon in-game.
3. Press the right mouse button to enter and exit aiming mode.

When Toggleable Aiming is disabled, the weapon uses its normal aiming behavior.

## Notes

- The feature is configured individually for each weapon.
- The weapon must use a compatible configuration for the feature to work.
- Make sure the JSON configuration is valid after editing it.
