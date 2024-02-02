# Unity Runtime Utility Library

## MaterialExtensions

### `GetRenderingMode`

Gets the rendering mode of the Material.

```csharp
Material material = // Your Material instance;
MaterialExtensions.RenderingMode mode = material.GetRenderingMode();
```
**Parameters:** 

- `material`: The Material instance.

**Returns:**

- `mode`: The rendering mode of the Material.

### `SetRenderingMode`

Sets the rendering mode of the Material.

```csharp
Material material = // Your Material instance;
MaterialExtensions.RenderingMode renderingMode = MaterialExtensions.RenderingMode.Fade;
material.SetRenderingMode(renderingMode);
```
**Parameters:** 

- `material`: The Material instance.
- `renderingMode`: The rendering mode to set.

**Returns:**

- None

## RenderingMode Enumeration

### `Opaque`

Opaque rendering mode.

### `Cutout`

Cutout rendering mode.

### `Fade`

Fade rendering mode.

### `Transparent`

Transparent rendering mode.