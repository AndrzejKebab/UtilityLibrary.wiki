# UtilityLibrary.Unity.Runtime

## Event Handling

### `AddEvent`

Adds an event to the specified animation clip.

```csharp
myAnimation.AddEvent("MyClip", "OnEvent", 2.5f);
```

**Parameters:** 

- `clipName`: The name of the clip to add the event to.
- `methodName`: The name of the method to be called when the event is triggered.
- `time`: The time at which the event should be triggered.

**Returns:**

- `Animation`: The animation with the added event.

### `RemoveEvent`

Removes an event from the specified animation clip.

```csharp
myAnimation.RemoveEvent("MyClip", "OnEvent");
```

**Parameters:** 

- `clipName`: The name of the clip to remove the event from.
- `methodName`: The name of the method associated with the event to be removed.

**Returns:**

- `Animation`: The animation with the removed event.

## Animation Properties

### `SetSpeed`

Sets the speed of the animation.

```csharp
myAnimation.SetSpeed(1.5f);
```

**Parameters:** 

- `speed`: The speed to set.

**Returns:**

- `Animation`: The animation with the set speed.

### `SetTime`

Sets the time of the animation.

```csharp
myAnimation.SetTime(3f);
```

**Parameters:** 

- `time`: The time to set.

**Returns:**

- `Animation`: The animation with the set time.

### `SetProgress`

Sets the progress of the animation.

```csharp
myAnimation.SetProgress(0.75f);
```

**Parameters:** 

- `progress`: The progress to set.

**Returns:**

- `Animation`: The animation with the set progress.

### `GetPlayingClip`

Gets the currently playing clip of the animation.

```csharp
AnimationClip playingClip = myAnimation.GetPlayingClip();
```

**Returns:**

- `AnimationClip`: The currently playing clip.
```