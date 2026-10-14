# ADS Constraint

## Overview

This one adds an ability to reload while ads keeping your weapon aiming position

## Configuration

This one goes inside your features section of your weapons.json file

### Example

```json
{
  "type": "AdsConstraint",
  "enabled": true,
  "camera": true,
  "cameraConstraint": 0.6
}
```

### Options

| Property | Description |
|---|---|
| `enabled` | Enables or disables the ADS constraint. |
| `camera` | Enables or disables camera stabilization. |
| `cameraConstraint` | Controls the camera constraint value. |
