# SharedArray\<T, TNative\> Class

The `SharedArray<T, TNative>` and `SharedArray<T>` classes provide a flexible array implementation that can be used as both a `NativeArray` and a managed array. This allows seamless integration of managed arrays and NativeArrays, enabling easy interoperability in Unity.

## Unity.Runtime Namespace

### SharedArray\<T, TNative\>

#### Properties

- **Length:** Gets the length of the shared array.

#### Constructors

- **SharedArray(T[] managed):** Initializes the SharedArray with a managed array.
- **SharedArray(int size):** Initializes the SharedArray with a specified size.

#### Methods

- **Initialize(T[] managed):** Initializes the SharedArray with a managed array.
- **Initialize():** Initializes the SharedArray.
- **CreateNativeAlias():** Creates a NativeArray alias for the managed array.
- **GetPinnableReference():** Allows taking a pointer of the SharedArray in 'fixed' statements.
- **Resize(int newSize):** Resizes the array to a new size.
- **Clear():** Clears all elements in the array.
- **GetEnumerator():** Gets an enumerator for the array.

#### Operators

- **Implicit conversion to NativeArray\<TNative\>:** Allows implicit conversion to a NativeArray of the specified Native type.
- **Implicit conversion to T[]: **Allows implicit conversion to a managed array.

#### IDisposable Implementation

- **Dispose():** Disposes of the array.

#### IEnumerable\<T\> Implementation

- **GetEnumerator():** Returns an enumerator for the managed array.

#### Finalizer

- **~SharedArray():** Disposes of the array in the finalizer.

### SharedArray\<T\>

#### Constructors

- **SharedArray(T[] managed):** Initializes the SharedArray with a managed array.
- **SharedArray(int size):** Initializes the SharedArray with a specified size.

#### Implicit Conversion

- **Implicit conversion to NativeArray\<T\>:** Allows implicit conversion to a NativeArray.

#### Methods

- **Initialize(T[] managed):** Initializes the SharedArray with a managed array.

#### Inheritance

- **Inherits from SharedArray\<T, T\>:** Inherits the shared functionality with a native type matching the source type.

## Usage Example

```csharp
// Create a SharedArray with a managed array of integers
SharedArray<int> sharedArray = new SharedArray<int>(new int[] { 1, 2, 3 });

// Access the array length
int length = sharedArray.Length;

// Implicitly convert to NativeArray for use in Unity jobs
NativeArray<int> nativeArray = sharedArray;
int[] managedArray = sharedArray;

// Iterate over the elements using foreach
foreach (int value in sharedArray)
{
    Debug.Log(value);
}

// Resize the array
sharedArray.Resize(5);

// Clear all elements in the array
sharedArray.Clear();

// Dispose of the array when done
sharedArray.Dispose();
```

These `SharedArray` classes provide a powerful and convenient way to work with both managed arrays and `NativeArrays` in Unity, enabling seamless integration between managed and native code. The classes ensure proper disposal and safety checks for Unity Editor compatibility.