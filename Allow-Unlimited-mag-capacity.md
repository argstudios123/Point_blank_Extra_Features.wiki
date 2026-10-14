# Unlimited Magazine Capacity

## Overview

Point Blank Extra Features allows content pack creators to set unlimited magazine capacity directly inside individual fire modes.

This allows weapons to have different magazine capacity settings for each fire mode, including unlimited ammunition capacity.

## Configuration

Set `maxAmmoCapacity` to `"infinite"` inside the desired fire mode.

### Example

```json
{
  "type": "FireMode",
  "fireModes": [
    {
      "name": "full_auto",
      "displayName": "label.pointblank.fireMode.full_auto",
      "type": "AUTOMATIC",
      "rpm": 820,
      "damage": 6,
      "maxAmmoCapacity": "infinite"
    },
    {
      "name": "semi_auto",
      "displayName": "label.pointblank.fireMode.semi_auto",
      "type": "SINGLE",
      "rpm": 800,
      "damage": 6
    }
  ]
}
```

## Configuration Options

| Property | Description |
|---|---|
| `maxAmmoCapacity` | Defines the magazine capacity for the fire mode. |
| `"infinite"` | Sets unlimited magazine capacity for that fire mode. |

## Notes

- `maxAmmoCapacity` can be configured individually for each fire mode.
- Only fire modes configured with `"maxAmmoCapacity": "infinite"` receive unlimited magazine capacity.
- Fire modes without this setting retain their normal magazine capacity behavior.