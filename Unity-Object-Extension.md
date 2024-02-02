# UtilityLibrary.Unity.Runtime

## `SafeDestroy`

A utility method for safely destroying Unity objects, considering both play mode and edit mode.

```csharp
Object obj = // Obtain a Unity Object;
obj.SafeDestroy();
```

**Parameters:** 

- `obj`: The Unity Object to destroy.

This method checks whether the application is playing or in edit mode. If in edit mode (Unity Editor), it uses `Object.DestroyImmediate` to immediately destroy the object, bypassing the normal destruction process. In play mode, it uses `Object.Destroy` for the regular destruction.

This is useful for handling object destruction consistently across both play and edit modes, especially when dealing with objects that should be destroyed immediately in edit mode to avoid potential issues.

**Note:** This method assumes that the `UNITY_EDITOR` compilation flag is defined when the code is being executed in the Unity Editor. If not defined, it will always use `Object.Destroy` regardless of the application state.