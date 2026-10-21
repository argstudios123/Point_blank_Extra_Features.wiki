# ADS Reload Zoom Control

## Overview

ADS Reload Zoom Control allows content pack creators to customize how the camera zoom transitions during weapon reloading while aiming down sights (ADS).

## Configuration

Add the `AdsReloadZoomControl` feature to the weapon's JSON configuration.

### Example

```json
{
  "type": "AdsReloadZoomControl",
  "enabled": true,
  "zoom_type": "smooth",
  "amount": 0.06
}
```

### Configuration Options

| Property | Description |
|---|---|
| `enabled` | Enables or disables the feature. |
| `zoom_type` | Sets the zoom transition easing style. |
| `amount` | Controls the zoom transition amount. |

### Available Zoom Types

| Value | Description |
|---|---|
| `linear` | Uses a linear transition. |
| `smooth` | Uses a smooth transition. |
| `ease_in` | Starts slowly and accelerates. |
| `ease_out` | Starts quickly and slows down. |
| `ease_in_out` | Starts slowly, accelerates, then slows down. |
| `sine_in` | Uses a sine-based ease-in transition. |
| `sine_out` | Uses a sine-based ease-out transition. |
| `sine_in_out` | Uses a sine-based ease-in-out transition. |