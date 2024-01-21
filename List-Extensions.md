# UtilityLibrary.Core

## RemoveDuplicates

Removes duplicate elements from a list.

```csharp
using UtilityLibrary.Core;
using UtilityLibrary.Core.LinqReplacement;
using System;
using System.Collections.Generic;

List<int> list = new List<int> { 1, 2, 3, 3, 4, 5, 5, 5 };
list.RemoveDuplicates();

// Result: list = [1, 2, 3, 4, 5]
```