# UtilityLibrary.Core

## IsNullOrEmpty

Checks if the `IList` is null or empty.

```csharp
using UtilityLibrary.Core;
using System;
using System.Collections.Generic;

List<int> list1 = new List<int>();
List<int> list2 = null;

bool isNullOrEmpty1 = list1.IsNullOrEmpty();
bool isNullOrEmpty2 = list2.IsNullOrEmpty();

// Result: isNullOrEmpty1 = true, isNullOrEmpty2 = true
```

## IsEmpty

Checks if the `IList` is empty, throwing an exception if it is null.

```csharp
using UtilityLibrary.Core;
using System;
using System.Collections.Generic;

List<int> list = new List<int>();

bool isEmpty = list.IsEmpty();

// Result: isEmpty = true
```

## Swap

Swaps the elements at the specified indices in the list.

```csharp
using UtilityLibrary.Core;
using System;
using System.Collections.Generic;

List<int> list = new List<int> { 1, 2, 3, 4, 5 };

list.Swap(1, 3);

// Result: list = [1, 4, 3, 2, 5]
```

## AddUnique

Adds an item to the list if it is not already present.

```csharp
using UtilityLibrary.Core;
using System;
using System.Collections.Generic;

List<int> list = new List<int> { 1, 2, 3 };

bool added = list.AddUnique(4);

// Result: added = true, list = [1, 2, 3, 4]
```

## InsertUnique

Inserts an item into the list at the specified index, if it is not already present.

```csharp
using UtilityLibrary.Core;
using System;
using System.Collections.Generic;

List<int> list = new List<int> { 1, 2, 3 };

bool inserted = list.InsertUnique(1, 4);

// Result: inserted = true, list = [1, 4, 2, 3]
```

## InsertRangeUnique

Inserts a range of items into the list at the specified index, skipping any items that are already present.

```csharp
using UtilityLibrary.Core;
using System;
using System.Collections.Generic;

List<int> list = new List<int> { 1, 2, 3 };

int count = list.InsertRangeUnique(1, new List<int> { 4, 5, 2 });

// Result: count = 2, list = [1, 4, 5, 2, 3]
```

## TryGetValue

Tries to get a value from the list.

```csharp
using UtilityLibrary.Core;
using System;
using System.Collections.Generic;

List<int> list = new List<int> { 1, 2, 3 };

int value = list.TryGetValue(2);

// Result: value = 2
```

## GetAndRemove

Gets a value from the list and removes it.

```csharp
using UtilityLibrary.Core;
using System;
using System.Collections.Generic;

List<int> list = new List<int> { 1, 2, 3 };

int value = list.GetAndRemove(2);

// Result: value = 2, list = [1, 3]
```

## Before

Gets the item before the specified item in the list.

```csharp
using UtilityLibrary.Core;
using System;
using System.Collections.Generic;

List<int> list = new List<int> { 1, 2, 3 };

int before = list.Before(2);

// Result: before = 1
```

## After

Gets the item after the specified item in the list.

```csharp
using UtilityLibrary.Core;
using System;
using System.Collections.Generic;

List<int> list = new List<int> { 1, 2, 3 };

int after = list.After(2);

// Result: after = 3
```

## Find

Finds the first item in the list that matches the specified predicate.

```csharp
using UtilityLibrary.Core;
using System;
using System.Collections.Generic;

List<int> list = new List<int> { 1, 2, 3, 4, 5 };

int found = list.Find(x => x % 2 == 0);

// Result: found = 2
```

## FindAll

Finds all items in the list that match the specified predicate.

```csharp
using UtilityLibrary.Core;
using System;
using System.Collections.Generic;

List<int> list = new List<int> { 1, 2, 3, 4, 5 };

List<int> foundAll = list.FindAll(x => x % 2 == 0);

// Result: foundAll = [2, 4]
```

## MoveUp / MoveDown

Moves an item up or down in the list by a specified number of steps.

```csharp
using UtilityLibrary.Core;
using System;
using System.Collections.Generic;

List<int> list = new List<int> { 1, 2, 3, 4, 5 };

list.MoveUp(3, 2);

// Result: list = [1, 3,

 4, 2, 5]

list.MoveDown(3, 2);

// Result: list = [1, 4, 2, 3, 5]
```

## RemoveStartRepeat

Removes repeated items from the start of the list.

```csharp
using UtilityLibrary.Core;
using System;
using System.Collections.Generic;

List<int> list = new List<int> { 1, 1, 2, 3, 4 };

list.RemoveStartRepeat();

// Result: list = [2, 3, 4]
```

## RemoveEndRepeat

Removes repeated items from the end of the list.

```csharp
using UtilityLibrary.Core;
using System;
using System.Collections.Generic;

List<int> list = new List<int> { 1, 2, 3, 4, 4 };

list.RemoveEndRepeat();

// Result: list = [1, 2, 3]
```

## Distinct

Removes duplicate items from the list.

```csharp
using UtilityLibrary.Core;
using System;
using System.Collections.Generic;

List<int> list = new List<int> { 1, 2, 3, 2, 4, 5, 4 };

list.Distinct();

// Result: list = [1, 2, 3, 4, 5]
```

# UtilityLibrary.Core.LinqReplacement

## First

Returns the first element of a list, or a default value if the list is null or empty.

```csharp
using UtilityLibrary.Core.LinqReplacement;

List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

int firstNumber = numbers.First();

// Result: 1
```

## First with Predicate

Returns the first element of a list that satisfies a specified condition, or a default value if no such element is found.

```csharp
using UtilityLibrary.Core.LinqReplacement;

List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

int firstEvenNumber = numbers.First(x => x % 2 == 0);

// Result: 2
```

## First (with Count)

Returns a specified number of contiguous elements from the start of a list, optionally filtering the elements with a predicate.

```csharp
using UtilityLibrary.Core.LinqReplacement;

List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

List<int> firstThreeNumbers = numbers.First(3);

// Result: [1, 2, 3]
```

## Last

Returns the last element of a list, or a default value if the list is null or empty.

```csharp
using UtilityLibrary.Core.LinqReplacement;

List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

int lastNumber = numbers.Last();

// Result: 5
```

## Last with Predicate

Returns the last element of a list that satisfies a specified condition, or a default value if no such element is found.

```csharp
using UtilityLibrary.Core.LinqReplacement;

List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

int lastOddNumber = numbers.Last(x => x % 2 != 0);

// Result: 5
```

## Last (with Count)

Returns a specified number of contiguous elements from the end of a list, optionally filtering the elements with a predicate.

```csharp
using UtilityLibrary.Core.LinqReplacement;

List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

List<int> lastTwoNumbers = numbers.Last(2);

// Result: [4, 5]
```

## Contains with Predicate

Determines whether a list contains elements that satisfy a specified condition.

```csharp
using UtilityLibrary.Core.LinqReplacement;

List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

bool containsEvenNumber = numbers.Contains(x => x % 2 == 0);

// Result: true
```