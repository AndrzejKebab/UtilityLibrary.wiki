# UtilityLibrary.Unity.Runtime

## Arrival Status

### `IsArrive`

Checks if the NavMeshAgent has arrived at its destination.

```csharp
bool hasArrived = navMeshAgent.IsArrive();
```

**Parameters:** 
- `{NavMeshAgent} agent`: The NavMeshAgent instance.

**Returns:**
- `{bool}`: Returns true if the agent is active, on the NavMesh, not pending a path, and within stopping distance of its destination. Returns false otherwise.