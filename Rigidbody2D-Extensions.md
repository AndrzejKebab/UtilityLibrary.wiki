# UtilityLibrary.Unity.Runtime

## Momentum Control

### `ClearMomentum`

Clears the momentum of the Rigidbody2D instance.

```csharp
rigidbody.ClearMomentum();
```

**Parameters:** 
- `{Rigidbody2D} rigidbody`: The Rigidbody2D instance.

**Returns:**
- `void`

## Position Control

### Set Position

#### `SetPositionX`

Sets the x position of the Rigidbody2D instance.

```csharp
rigidbody.SetPositionX(2.0f);
```

#### `SetPositionY`

Sets the y position of the Rigidbody2D instance.

```csharp
rigidbody.SetPositionY(3.0f);
```

**Parameters:** 
- `{float} x`: The x position.
- `{float} y`: The y position.

**Returns:**
- `void`

### Get Position

#### `GetPositionX`

Gets the x position of the Rigidbody2D instance.

```csharp
float xPos = rigidbody.GetPositionX();
```

#### `GetPositionY`

Gets the y position of the Rigidbody2D instance.

```csharp
float yPos = rigidbody.GetPositionY();
```

**Parameters:** 
- `{Rigidbody2D} rigidbody`: The Rigidbody2D instance.

**Returns:**
- `{float}`: The x or y position.

## Velocity Control

### Set Velocity

#### `SetVelocityX`

Sets the x velocity of the Rigidbody2D instance.

```csharp
rigidbody.SetVelocityX(5.0f);
```

#### `SetVelocityY`

Sets the y velocity of the Rigidbody2D instance.

```csharp
rigidbody.SetVelocityY(-2.0f);
```

**Parameters:** 
- `{float} x`: The x velocity.
- `{float} y`: The y velocity.

**Returns:**
- `void`

### Get Velocity

#### `GetVelocityX`

Gets the x velocity of the Rigidbody2D instance.

```csharp
float xVel = rigidbody.GetVelocityX();
```

#### `GetVelocityY`

Gets the y velocity of the Rigidbody2D instance.

```csharp
float yVel = rigidbody.GetVelocityY();
```

**Parameters:** 
- `{Rigidbody2D} rigidbody`: The Rigidbody2D instance.

**Returns:**
- `{float}`: The x or y velocity.

### Add Velocity

#### `AddVelocityX`

Adds to the x velocity of the Rigidbody2D instance.

```csharp
rigidbody.AddVelocityX(2.0f);
```

#### `AddVelocityY`

Adds to the y velocity of the Rigidbody2D instance.

```csharp
rigidbody.AddVelocityY(-1.0f);
```

**Parameters:** 
- `{float} x`: The x velocity to add.
- `{float} y`: The y velocity to add.