# UtilityLibrary.Core.LinqReplacement

## Any

Determines whether a sequence contains any elements.

```csharp
using UtilityLibrary.Core.LinqReplacement;

List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

bool hasAnyNumbers = numbers.Any();

// Result: true
```

## Any with Predicate

Determines whether any element of a sequence satisfies a condition.

```csharp
using UtilityLibrary.Core.LinqReplacement;

List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

bool hasEvenNumber = numbers.Any(x => x % 2 == 0);

// Result: true
```

## First

Returns the first element of a sequence, or a default value if the sequence contains no elements.

```csharp
using UtilityLibrary.Core.LinqReplacement;

List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

int firstNumber = numbers.First();

// Result: 1
```

## First (with Count)

Returns the first specified number of elements from a sequence.

```csharp
using UtilityLibrary.Core.LinqReplacement;

List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

List<int> firstTwoNumbers = numbers.First(2);

// Result: [1, 2]
```

## Last

Returns the last element of a sequence, or a default value if the sequence contains no elements.

```csharp
using UtilityLibrary.Core.LinqReplacement;

List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

int lastNumber = numbers.Last();

// Result: 5
```

## Last (with Count)

Returns the last specified number of elements from a sequence.

```csharp
using UtilityLibrary.Core.LinqReplacement;

List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

List<int> lastTwoNumbers = numbers.Last(2);

// Result: [4, 5]
```

## ToArray

Creates an array from an `IEnumerable<T>`.

```csharp
using UtilityLibrary.Core.LinqReplacement;

List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

int[] numbersArray = numbers.ToArray();

// Result: array[1, 2, 3, 4, 5]
```

## ToList

Creates a `List<T>` from an `IEnumerable<T>`.

```csharp
using UtilityLibrary.Core.LinqReplacement;

IEnumerable<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

List<int> numbersList = numbers.ToList();

// Result: list[1, 2, 3, 4, 5]
```