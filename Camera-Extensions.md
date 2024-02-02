# UtilityLibrary.Unity.Runtime

## Coordinate Conversion

### `ScreenToWorldPointIgnoreDeep`

Converts a screen point to a world point, ignoring the depth component.

```csharp
// Example of usage
Vector3 worldPosition = camera.ScreenToWorldPointIgnoreDeep(new Vector3(screenX, screenY, 0f));
```

**Parameters:** 
- `{Vector3} position`: The screen position to convert.

**Returns:**
- `{Vector3}`: The converted world position.

## Meter / Pixel Calculation

### `MetersPerPixel`

Calculates the size of a meter in pixels for an orthographic camera.

```csharp
// Example of usage
float meterPerPixel = orthographicCamera.MetersPerPixel();
```

**Parameters:** 
- No parameters.

**Returns:**
- `{float}`: The size of a meter in pixels.

### `PixelsPerMeter`

Calculates the size of a pixel in meters for an orthographic camera.

```csharp
// Example of usage
float pixelPerMeter = orthographicCamera.PixelsPerMeter();
```

**Parameters:** 
- No parameters.

**Returns:**
- `{float}`: The size of a pixel in meters.

## Capture

### `Capture`

Captures the current view of the camera as a Texture2D.

```csharp
// Example of usage
Texture2D capturedTexture = camera.Capture();
```

**Parameters:** 
- No parameters.

**Returns:**
- `{Texture2D}`: The captured view as a Texture2D.

### `Capture` (with Rect)

Captures a portion of the current view of the camera as a Texture2D.

```csharp
// Example of usage
Texture2D capturedTexture = camera.Capture(new Rect(0, 0, captureWidth, captureHeight));
```

**Parameters:** 
- `{Rect} rect`: The portion of the view to capture.

**Returns:**
- `{Texture2D}`: The captured view as a Texture2D.

## Size Conversion

### `ScreenToWorldSize`

Converts a size in pixels to a size in world units.

```csharp
// Example of usage
float worldSize = camera.ScreenToWorldSize(pixelSize, clipPlaneDistance);
```

**Parameters:** 
- `{float} pixelSize`: The size in pixels to convert.
- `{float} clipPlane`: The distance from the camera at which the conversion should be performed.

**Returns:**
- `{float}`: The converted size in world units.

### `WorldToScreenSize`

Converts a size in world units to a size in pixels.

```csharp
// Example of usage
float pixelSize = camera.WorldToScreenSize(worldSize, clipPlaneDistance);
```

**Parameters:** 
- `{float} worldSize`: The size in world units to convert.
- `{float} clipPlane`: The distance from the camera at which the conversion should be performed.

**Returns:**
- `{float}`: The converted size in pixels.

## Clip Plane Calculation

### `GetClipPlane`

Calculates the clip plane for the camera at a given point.

```csharp
// Example of usage
Vector4 clipPlane = camera.GetClipPlane(point, normal);
```

**Parameters:** 
- `{Vector3} point`: The point at which to calculate the clip plane.
- `{Vector3} normal`: The normal of the clip plane.

**Returns:**
- `{Vector4}`: The calculated clip plane.

## Z Buffer

### `GetZBufferParams`

Gets the parameters of the Z buffer for the camera.

```csharp
// Example of usage
Vector4 zBufferParams = camera.GetZBufferParams();
```

**Parameters:** 
- No parameters.

**Returns:**
- `{Vector4}`: The parameters of the Z buffer.