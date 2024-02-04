# UtilityLibrary.Core

## `AsCoroutine`

Converts the `Task` into an `IEnumerator` for Unity coroutine usage.

```csharp
Task myTask = // initialize your Task
IEnumerator coroutine = myTask.AsCoroutine();
```

**Parameters:** 

- `task`: The `Task` to convert.

**Returns:**

- `coroutine`: An `IEnumerator` representation of the `Task`.

**Usage:**

```csharp
async void MyMethod()
{
    Task myTask = SomeAsyncMethod();
    yield return myTask.AsCoroutine();
    // Continue with the rest of the coroutine logic...
}
```

**Note:**

- When used on a faulted `Task`, `GetResult()` will propagate the original exception. See: [Task Exception Handling in .NET 4.5](https://devblogs.microsoft.com/pfxteam/task-exception-handling-in-net-4-5/)