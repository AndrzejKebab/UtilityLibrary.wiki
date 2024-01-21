# UtilityLibrary.Core.LinqReplacement

## First

Returns the first element of an array, or a default value if the array contains no elements.

```csharp
using UtilityLibrary.Core.LinqReplacement;

int[] numbers = { 1, 2, 3, 4, 5 };

int firstNumber = numbers.First();

// Result: 1
```

## First with Predicate

Returns the first element of an array that satisfies a specified condition, or a default value if no such element is found.

```csharp
using UtilityLibrary.Core.LinqReplacement;

int[] numbers = { 1, 2, 3, 4, 5 };

int firstEvenNumber = numbers.First(x => x % 2 == 0);

// Result: 2
```

## Last

Returns the last element of an array, or a default value if the array contains no elements.

```csharp
using UtilityLibrary.Core.LinqReplacement;

int[] numbers = { 1, 2, 3, 4, 5 };

int lastNumber = numbers.Last();

// Result: 5
```

## Last with Predicate

Returns the last element of an array that satisfies a specified condition, or a default value if no such element is found.

```csharp
using UtilityLibrary.Core.LinqReplacement;

int[] numbers = { 1, 2, 3, 4, 5 };

int lastEvenNumber = numbers.Last(x => x % 2 == 0);

// Result: 4
```

## Contains

Determines whether an array contains a specific value.

```csharp
using UtilityLibrary.Core.LinqReplacement;

string[] fruits = { "apple", "banana", "orange" };

bool containsBanana = fruits.Contains("banana");

// Result: true
```

## Contains with Predicate

Determines whether an array contains elements that satisfy a specified condition.

```csharp
using UtilityLibrary.Core.LinqReplacement;

int[] numbers = { 1, 2, 3, 4, 5 };

bool containsEvenNumber = numbers.Contains(x => x % 2 == 0);

// Result: true
```

These examples showcase the usage of each method in different scenarios, making it clear how to apply them in various situations.