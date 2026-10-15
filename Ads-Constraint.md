# ADS Constraint

## Overview

ADS Constraint stabilizes the player's camera while aiming down sights (ADS), preventing unwanted camera rotation caused by weapon animations.

## How to implment

First you need to do some work in blockbench .

Create a bone which is a group called "constraint" and put it under your main gun bone 
 


Add the `AdsConstraint` feature to your weapon's JSON configuration.

### Example

```json
{
  "type": "AdsConstraint",
  "enabled": true,
  "camera": true,
  "cameraConstraint": 0.6
}
```

### Configuration Options

| Property | Description |
|---|---|
| `type` | Specifies the feature type. Must be `AdsConstraint`. |
| `enabled` | Enables or disables the feature. |
| `camera` | Enables or disables camera stabilization. |
| `cameraConstraint` | Controls the camera constraint value. |