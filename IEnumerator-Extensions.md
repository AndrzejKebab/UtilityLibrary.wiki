# UtilityLibrary.Core

## `ToEnumerable`

Converts an `IEnumerator<T>` to an `IEnumerable<T>`.

```csharp
IEnumerator<T> source = // initialize your IEnumerator<T>
IEnumerable<T> enumerable = IEnumeratorExtensions.ToEnumerable(source);
```

**Parameters:** 

- `source`: An instance of `IEnumerator<T>`.

**Returns:**

- `enumerable`: An `IEnumerable<T>` with the same elements as the input instance.