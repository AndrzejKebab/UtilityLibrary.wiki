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

## Random

### Random<T>(this IList<T> list)

Returns a random item from the list.

```csharp
// Example usage
List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };
var randomItem = numbers.Random();
Console.WriteLine($"Random item: {randomItem}");
```

**Parameters:**
- `list` (IList&lt;T&gt;): The list to get a random item from.

**Returns:**
- `T`: A random item from the list, or the default value for the type if the list is empty.

### Random<T>(this IList<T> list, Predicate<T> predicate)

Returns a random item from the list that matches a predicate.

```csharp
// Example usage with a predicate
List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };
var randomEvenNumber = numbers.Random(x => x % 2 == 0);
Console.WriteLine($"Random even number: {randomEvenNumber}");
```

**Parameters:**
- `list` (IList&lt;T&gt;): The list to get a random item from.
- `predicate` (Predicate&lt;T&gt;): A function to test each item for a condition.

**Returns:**
- `T`: A random item from the list that matches the predicate, or the default value for the type if no items match the predicate.

### Random<T>(this IList<T> list, int count, bool allowRepeat = false)

Returns a specified number of random items from the list.

```csharp
// Example usage with count and disallowing repeats
List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };
var randomNumbers = numbers.Random(3, allowRepeat: false);
Console.WriteLine($"Random numbers: {string.Join(", ", randomNumbers)}");
```

**Parameters:**
- `list` (IList&lt;T&gt;): The list to get random items from.
- `count` (int): The number of random items to get.
- `allowRepeat` (bool): Whether to allow the same item to be chosen more than once.

**Returns:**
- `List&lt;T&gt;`: A list of random items from the list.

### Random<T>(this IList<T> list, Func<T, int> weightGetter)

Returns a random item from the list, with the probability of choosing each item proportional to its weight.

```csharp
// Example usage with weights
List<string> fruits = new List<string> { "Apple", "Banana", "Orange" };
var randomFruit = fruits.Random(fruit => fruit.Length);
Console.WriteLine($"Random fruit: {randomFruit}");
```

**Parameters:**
- `list` (IList&lt;T&gt;): The list to get a random item from.
- `weightGetter` (Func&lt;T, int&gt;): A function to get the weight of each item.

**Returns:**
- `T`: A random item from the list, chosen with probability proportional to its weight.

### Random<T>(this IList<T> list, Func<T, float> weightGetter, int count)

Returns a specified number of random items from the list, with the probability of choosing each item proportional to its weight.

```csharp
// Example usage with weights and count
List<string> fruits = new List<string> { "Apple", "Banana", "Orange" };
var randomFruits = fruits.Random(fruit => fruit.Length, count: 2);
Console.WriteLine($"Random fruits: {string.Join(", ", randomFruits)}");
```

**Parameters:**
- `list` (IList&lt;T&gt;): The list to get random items from.
- `weightGetter` (Func&lt;T, float&gt;): A function to get the weight of each item.
- `count` (int): The number of random items to get.

**Returns:**
- `List&lt;T&gt;`: A list of random items from the list, chosen with probability proportional to their weights.