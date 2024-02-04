# UtilityLibrary.Unity.Runtime.Patterns

## Observer\<T\> Class

The `Observer<T>` class is a generic observer pattern implementation for Unity, allowing monitoring and reacting to changes in a value of type `T`. This class is particularly useful for implementing reactive programming patterns in Unity applications.

### Properties

#### `Value`

- Type: `T`
- Get/Set: The current value being observed. Setting a new value triggers the observer's callback.

### Constructors

#### `Observer(T value, UnityAction<T> callback = null)`

- Parameters:
  - `value`: The initial value of the observer.
  - `callback`: An optional callback function to be invoked when the value changes.

### Methods

#### `Set(T value)`

Sets a new value for the observer, triggering the callback if the new value is different from the current one.

#### `Invoke()`

Invokes the callback with the current value.

#### `AddListener(UnityAction<T> callback)`

Adds a new listener to the observer, registering a callback function to be invoked when the value changes.

#### `RemoveListener(UnityAction<T> callback)`

Removes a listener from the observer, unregistering a previously added callback function.

#### `RemoveAllListeners()`

Removes all listeners from the observer, clearing all registered callback functions.

#### `Dispose()`

Disposes of the observer, removing all listeners and resetting the value to its default.

### Unity-specific Implementation

The class includes Unity-specific features:

- Serialization attributes for Unity Editor (`SerializeField`).
- UnityEvent (`UnityEvent<T>`) for callback handling.
- Implicit operator for type conversion (`public static implicit operator T(Observer<T> observer)`).

### Usage Example

```csharp
// Create an Observer with an initial value of 10
Observer<int> myObserver = new Observer<int>(10, HandleValueChange);

// Set a new value, triggering the callback
myObserver.Set(20);

// Access the current value
int currentValue = myObserver.Value;

// Add a listener for future value changes
myObserver.AddListener(HandleValueChange);

// Remove the listener
myObserver.RemoveListener(HandleValueChange);

// Dispose of the observer
myObserver.Dispose();

// Callback function
void HandleValueChange(int newValue)
{
    Debug.Log($"Value changed to: {newValue}");
}
```

This class provides a flexible and generic way to implement the observer pattern in Unity applications, allowing for reactive responses to changing values.