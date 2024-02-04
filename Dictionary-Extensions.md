# UtilityLibrary.Core

## `MergeDictionaries`

Merges multiple dictionaries into a single dictionary. If keys are duplicated, values from later dictionaries override values from earlier dictionaries.

```csharp
IEnumerable<Dictionary<T1, T2>> dicts = // initialize your collection of dictionaries
Dictionary<T1, T2> mergedDict = DictionaryExtensions.MergeDictionaries(dicts);
```

**Parameters:** 

- `dicts`: An enumerable collection of dictionaries to be merged.

**Returns:**

- `mergedDict`: A merged dictionary containing all key-value pairs from the input dictionaries.