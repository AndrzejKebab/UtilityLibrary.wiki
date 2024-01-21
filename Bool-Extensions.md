# UtilityLibrary.Core

This utility library provides extension methods for boolean operations, allowing you to perform various logical operations on boolean values.

## And

### `And`

Performs a logical AND operation on two boolean values.

```csharp
using UtilityLibrary.Core;

bool firstCondition = true;
bool secondCondition = false;

bool result = firstCondition.And(secondCondition);

// Result: false
```

#### Parameters

- `boolean` (bool): The first boolean value.
- `other` (bool): The second boolean value.

#### Returns

- bool: The result of the logical AND operation.

## Or

### `Or`

Performs a logical OR operation on two boolean values.

```csharp
using UtilityLibrary.Core;

bool firstCondition = true;
bool secondCondition = false;

bool result = firstCondition.Or(secondCondition);

// Result: true
```

#### Parameters

- `boolean` (bool): The first boolean value.
- `other` (bool): The second boolean value.

#### Returns

- bool: The result of the logical OR operation.

## AndNot

### `AndNot`

Performs a logical AND operation on the first boolean value and the logical NOT of the second boolean value.

```csharp
using UtilityLibrary.Core;

bool firstCondition = true;
bool secondCondition = false;

bool result = firstCondition.AndNot(secondCondition);

// Result: true
```

#### Parameters

- `boolean` (bool): The first boolean value.
- `other` (bool): The second boolean value.

#### Returns

- bool: The result of the logical AND operation.

## OrNot

### `OrNot`

Performs a logical OR operation on the first boolean value and the logical NOT of the second boolean value.

```csharp
using UtilityLibrary.Core;

bool firstCondition = true;
bool secondCondition = false;

bool result = firstCondition.OrNot(secondCondition);

// Result: true
```

#### Parameters

- `boolean` (bool): The first boolean value.
- `other` (bool): The second boolean value.

#### Returns

- bool: The result of the logical OR operation.

## Xor

### `Xor`

Performs a logical XOR operation on two boolean values.

```csharp
using UtilityLibrary.Core;

bool firstCondition = true;
bool secondCondition = false;

bool result = firstCondition.Xor(secondCondition);

// Result: true
```

#### Parameters

- `boolean` (bool): The first boolean value.
- `other` (bool): The second boolean value.

#### Returns

- bool: The result of the logical XOR operation.