# UtilityLibrary.Unity.Runtime

## TransformExtensions

### `SetPositionX`

Sets the X-coordinate of the transform's position.

```csharp
transform.SetPositionX(5.0f);
```

**Parameters:** 

- `x`: The new X-coordinate.

---

### `SetPositionY`

Sets the Y-coordinate of the transform's position.

```csharp
transform.SetPositionY(3.0f);
```

**Parameters:** 

- `y`: The new Y-coordinate.

---

### `SetPositionZ`

Sets the Z-coordinate of the transform's position.

```csharp
transform.SetPositionZ(-2.0f);
```

**Parameters:** 

- `z`: The new Z-coordinate.

---

### `SetPositionXY`

Sets the X and Y coordinates of the transform's position.

```csharp
transform.SetPositionXY(2.0f, 4.0f);
```

**Parameters:** 

- `x`: The new X-coordinate.
- `y`: The new Y-coordinate.

---

### `SetPositionXZ`

Sets the X and Z coordinates of the transform's position.

```csharp
transform.SetPositionXZ(-3.0f, 1.0f);
```

**Parameters:** 

- `x`: The new X-coordinate.
- `z`: The new Z-coordinate.

---

### `SetPositionYZ`

Sets the Y and Z coordinates of the transform's position.

```csharp
transform.SetPositionYZ(2.0f, -1.0f);
```

**Parameters:** 

- `y`: The new Y-coordinate.
- `z`: The new Z-coordinate.

---

### `GetPositionX`

Gets the X-coordinate of the transform's position.

```csharp
float x = transform.GetPositionX();
```

**Returns:**

- `x`: The X-coordinate of the transform's position.

---

### `GetPositionY`

Gets the Y-coordinate of the transform's position.

```csharp
float y = transform.GetPositionY();
```

**Returns:**

- `y`: The Y-coordinate of the transform's position.

---

### `GetPositionZ`

Gets the Z-coordinate of the transform's position.

```csharp
float z = transform.GetPositionZ();
```

**Returns:**

- `z`: The Z-coordinate of the transform's position.

---

### `GetPositionXY`

Gets the X and Y coordinates of the transform's position as a Vector2.

```csharp
Vector2 xy = transform.GetPositionXY();
```

**Returns:**

- `xy`: The X and Y coordinates of the transform's position as a Vector2.

---

### `GetPositionXZ`

Gets the X and Z coordinates of the transform's position as a Vector2.

```csharp
Vector2 xz = transform.GetPositionXZ();
```

**Returns:**

- `xz`: The X and Z coordinates of the transform's position as a Vector2.

---

### `GetPositionYZ`

Gets the Y and Z coordinates of the transform's position as a Vector2.

```csharp
Vector2 yz = transform.GetPositionYZ();
```

**Returns:**

- `yz`: The Y and Z coordinates of the transform's position as a Vector2.