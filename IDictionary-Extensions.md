# UtilityLibrary.Core
## IDictionaryExtensions

A set of extension methods to enhance the functionality of dictionaries in C#.

### Null / Empty Checks

#### Generic Dictionary

- **IsNullOrEmpty\<TKey, TValue\>**
```csharp
IDictionary<string, int> myDictionary = null;
bool result = myDictionary.IsNullOrEmpty();  // Returns true
```

- **IsEmpty\<TKey, TValue\>**
```csharp
IDictionary<string, int> myDictionary = new Dictionary<string, int>();
bool result = myDictionary.IsEmpty();  // Returns true
```

#### Non-Generic Dictionary

- **IsNullOrEmpty**
```csharp
IDictionary myDictionary = null;
bool result = myDictionary.IsNullOrEmpty();  // Returns true
```

- **IsEmpty**
```csharp
IDictionary myDictionary = new Hashtable();
bool result = myDictionary.IsEmpty();  // Returns true
```

### Add T

#### Generic Dictionary

- **Add\<TKey, TValue\>**
```csharp
Dictionary<string, int> myDictionary = new Dictionary<string, int>();
myDictionary.Add("Key", 42);
```

- **TryAdd\<TKey, TValue\> (KeyValuePair)**
```csharp
Dictionary<string, int> myDictionary = new Dictionary<string, int>();
bool success = myDictionary.TryAdd(new KeyValuePair<string, int>("Key", 42));
```

- **TryAdd\<TKey, TValue\> (Separate Key and Value)**
```csharp
Dictionary<string, int> myDictionary = new Dictionary<string, int>();
bool success = myDictionary.TryAdd("Key", 42);
```

- **AddOrReplace\<TKey, TValue\>**
```csharp
Dictionary<string, int> myDictionary = new Dictionary<string, int>();
myDictionary.AddOrReplace("Key", 42);
```

- **AddRange\<TKey, TValue\>**
```csharp
Dictionary<string, int> myDictionary = new Dictionary<string, int>();
var newValues = new Dictionary<string, int> { { "Key1", 42 }, { "Key2", 24 } };
myDictionary.AddRange(newValues, replaceExisted: true);
```

### Add

#### Non-Generic Dictionary

- **TryAdd**
```csharp
Hashtable myDictionary = new Hashtable();
bool success = myDictionary.TryAdd("Key", "Value");
```

- **AddOrReplace**
```csharp
Hashtable myDictionary = new Hashtable();
myDictionary.AddOrReplace("Key", "Value");
```

- **AddRange**
```csharp
Hashtable myDictionary = new Hashtable();
var newValues = new Hashtable { { "Key1", "Value1" }, { "Key2", "Value2" } };
myDictionary.AddRange(newValues, replaceExisted: true);
```

### Merge T

- **Merge\<TKey, TValue\>**
```csharp
Dictionary<string, int> myDictionary = new Dictionary<string, int>();
var dict1 = new Dictionary<string, int> { { "Key1", 42 } };
var dict2 = new Dictionary<string, int> { { "Key2", 24 } };
myDictionary.Merge(dict1, dict2);
```

### Get T

#### Generic Dictionary

- **GetValue\<TKey, TValue\>**
```csharp
Dictionary<string, int> myDictionary = new Dictionary<string, int> { { "Key", 42 } };
int value = myDictionary.GetValue("Key");  // Returns 42
int defaultValue = myDictionary.GetValue("NonExistentKey", defaultValue: -1);  // Returns -1
```

- **GetOrAdd\<TKey, TValue\>**
```csharp
Dictionary<string, int> myDictionary = new Dictionary<string, int>();
int value = myDictionary.GetOrAdd("Key", defaultValue: 42);  // Returns 42, and "Key" is added with the default value
```

### Get

#### Non-Generic Dictionary

- **GetValue**
```csharp
Hashtable myDictionary = new Hashtable { { "Key", "Value" } };
object value = myDictionary.GetValue("Key");  // Returns "Value"
object defaultValue = myDictionary.GetValue("NonExistentKey", defaultValue: "Default");  // Returns "Default"
```

- **GetOrAdd**
```csharp
Hashtable myDictionary = new Hashtable();
object value = myDictionary.GetOrAdd("Key", defaultValue: "Value");  // Returns "Value", and "Key" is added with the default value
```

### Remove T

#### Generic Dictionary

- **RemoveValue\<TKey, TValue\>**
```csharp
Dictionary<string, int> myDictionary = new Dictionary<string, int> { { "Key", 42 } };
bool success = myDictionary.RemoveValue(42);  // Removes the key-value pair and returns true
```

### Remove

#### Non-Generic Dictionary

- **RemoveValue\<TValue\>**
```csharp
Hashtable myDictionary = new Hashtable { { "Key", "Value" } };
bool success = myDictionary.RemoveValue("Value");  // Removes the key-value pair and returns true
```