### Custom Crosshairs

The `custom_crosshair` feature allows content pack creators to replace the default Point Blank crosshair with their own custom textures. You can use either a **Point Blank-style crosshair layout** or a **static crosshair image** with a customizable size.

#### 1. Point Blank Crosshair Layout

Use the `pointblank` layout to display your custom crosshair texture using the Point Blank crosshair layout.
put this inside the features section array

**Example:**

```json
{
  "type": "custom_crosshair",
  "enabled": true,
  "texture": "textures/custom_crosshairs/argos_weaponry_crosshair.png",
  "layout": "pointblank"
}
```

**Configuration:**

- `type`: Must be set to `"custom_crosshair"`.
- `enabled`: Set to `true` to enable the feature or `false` to disable it.
- `texture`: Path to your custom crosshair texture.
- `layout`: Set to `"pointblank"` to use the Point Blank crosshair layout.

#### 2. Static Crosshair Image

If you want to display a single static crosshair image instead, use the `size` property instead of `layout`.

**Example:**

```json
{
  "type": "custom_crosshair",
  "enabled": true,
  "texture": "textures/item/custom_crosshairs/my_static_crosshair.png",
  "size": 32
}
```

**Configuration:**

- `type`: Must be set to `"custom_crosshair"`.
- `enabled`: Set to `true` to enable the feature or `false` to disable it.
- `texture`: Path to your custom crosshair image.
- `size`: Sets the crosshair's size. Replace `32` with any size value you want.

#### Important Notes

- Ensure your crosshair texture exists at the specified path in your content pack.
- Use `"layout": "pointblank"` for the Point Blank-style layout.
- Use `"size": 32` (or another size value) for a static crosshair image.
- For a static crosshair, use `size` instead of `layout`.