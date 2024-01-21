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