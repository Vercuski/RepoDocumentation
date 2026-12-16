# <a id="ONIONARCH_Tests_PersistenceTests_BulkCommandDbContextTests"></a> Class BulkCommandDbContextTests

Namespace: [ONIONARCH.Tests.PersistenceTests](ONIONARCH.Tests.PersistenceTests.md)  
Assembly: ONIONARCH.Tests.dll  

Tests for the EF Core bulk port ([IBulkCommandDbContext](ONIONARCH.Application.Abstractions.Context.IBulkCommandDbContext.md)) and the sample bulk commands,
wired exactly as a host wires them (<code>AddApplicationRegistration</code> + <code>AddPersistenceRegistrations</code>)
but against an in-memory SQLite database.

```csharp
[TestFixture]
public class BulkCommandDbContextTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[BulkCommandDbContextTests](ONIONARCH.Tests.PersistenceTests.BulkCommandDbContextTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Remarks

A test [IDatabaseProvider](ONIONARCH.Persistence.Providers.IDatabaseProvider.md) points both CQRS sides at SQLite, and the test project references
EFCore.BulkExtensions' SQLite adapter, so the entity-list operations run through the real library and
the set-based ones through EF Core's real SQL generation, without a database server.

## Methods

### <a id="ONIONARCH_Tests_PersistenceTests_BulkCommandDbContextTests_BulkDeleteAsync_Should_DeleteRows_ByKey"></a> BulkDeleteAsync\_Should\_DeleteRows\_ByKey\(\)

Verifies that an entity-list bulk delete removes exactly the rows with the given keys.

```csharp
[Test]
public Task BulkDeleteAsync_Should_DeleteRows_ByKey()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_BulkCommandDbContextTests_BulkInsertAsync_Should_InsertEveryEntity_AndRetrieveGeneratedKeys_WhenAsked"></a> BulkInsertAsync\_Should\_InsertEveryEntity\_AndRetrieveGeneratedKeys\_WhenAsked\(\)

Verifies that a bulk insert writes every entity and, when asked, reads the generated keys back.

```csharp
[Test]
public Task BulkInsertAsync_Should_InsertEveryEntity_AndRetrieveGeneratedKeys_WhenAsked()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_BulkCommandDbContextTests_BulkUpdateAsync_Should_WriteEachEntitysValues_ByKey"></a> BulkUpdateAsync\_Should\_WriteEachEntitysValues\_ByKey\(\)

Verifies that an entity-list bulk update writes each entity's values to the row with its key.

```csharp
[Test]
public Task BulkUpdateAsync_Should_WriteEachEntitysValues_ByKey()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_BulkCommandDbContextTests_BulkUpsertAsync_Should_InsertEntitiesWithUnsavedKeys_WithGeneratedKeys"></a> BulkUpsertAsync\_Should\_InsertEntitiesWithUnsavedKeys\_WithGeneratedKeys\(\)

Verifies that a bulk upsert inserts entities with an unsaved key as new rows with distinct
database-generated keys (read back when asked), rather than writing the unset key literally.

```csharp
[Test]
public Task BulkUpsertAsync_Should_InsertEntitiesWithUnsavedKeys_WithGeneratedKeys()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

#### Remarks

Only the insert half is asserted here: EFCore.BulkExtensions' SQLite adapter leaves identity keys out
of its <code>INSERT ... ON CONFLICT</code>, so on SQLite an existing entity is inserted again rather than
updated. Updating by key is verified against SQL Server and PostgreSQL, whose adapters match on the key.

### <a id="ONIONARCH_Tests_PersistenceTests_BulkCommandDbContextTests_DeleteWhereAsync_Should_DeleteMatchingRowsOnly"></a> DeleteWhereAsync\_Should\_DeleteMatchingRowsOnly\(\)

Verifies that a set-based delete removes exactly the rows its predicate matches.

```csharp
[Test]
public Task DeleteWhereAsync_Should_DeleteMatchingRowsOnly()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_BulkCommandDbContextTests_EntityListOperations_Should_DoNothing_WhenThereAreNoEntities"></a> EntityListOperations\_Should\_DoNothing\_WhenThereAreNoEntities\(\)

Verifies that an empty collection is a no-op for every entity-list operation.

```csharp
[Test]
public Task EntityListOperations_Should_DoNothing_WhenThereAreNoEntities()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_BulkCommandDbContextTests_EntityListOperations_Should_EnlistInTheUnitOfWorkTransaction"></a> EntityListOperations\_Should\_EnlistInTheUnitOfWorkTransaction\(\)

Verifies that entity-list operations (including the multi-step upsert) enlist in a transaction begun
through [IUnitOfWork](ONIONARCH.Application.Abstractions.IUnitOfWork.md), so rolling that transaction back discards their rows.

```csharp
[Test]
public Task EntityListOperations_Should_EnlistInTheUnitOfWorkTransaction()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_BulkCommandDbContextTests_EntityListOperations_Should_ThrowNotSupported_OnAPlatformWithoutABulkAdapter"></a> EntityListOperations\_Should\_ThrowNotSupported\_OnAPlatformWithoutABulkAdapter\(\)

Verifies that on a platform without a bulk adapter the entity-list operations fail fast with a
message naming the platform, before touching the database, while the set-based ones stay available.

```csharp
[Test]
public Task EntityListOperations_Should_ThrowNotSupported_OnAPlatformWithoutABulkAdapter()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_BulkCommandDbContextTests_SampleBulkCommands_Should_CreateUpsertUpdateAndDelete_ThroughTheSender"></a> SampleBulkCommands\_Should\_CreateUpsertUpdateAndDelete\_ThroughTheSender\(\)

Verifies the sample bulk commands end to end through [ISender](ONIONARCH.Application.Abstractions.ISender.md): create (returning keys),
upsert, update by key, and delete by key.

```csharp
[Test]
public Task SampleBulkCommands_Should_CreateUpsertUpdateAndDelete_ThroughTheSender()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_BulkCommandDbContextTests_SampleBulkCommands_Should_ReturnValidationFailure_WhenRequestIsEmpty"></a> SampleBulkCommands\_Should\_ReturnValidationFailure\_WhenRequestIsEmpty\(\)

Verifies that each sample bulk command reports an empty request as a validation failure rather
than issuing a statement.

```csharp
[Test]
public Task SampleBulkCommands_Should_ReturnValidationFailure_WhenRequestIsEmpty()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_BulkCommandDbContextTests_SetUp"></a> SetUp\(\)

Builds a fresh in-memory database and the host's Application and Persistence registrations.

```csharp
[SetUp]
public Task SetUp()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous setup.

### <a id="ONIONARCH_Tests_PersistenceTests_BulkCommandDbContextTests_TearDown"></a> TearDown\(\)

Disposes the scope, the container, and the in-memory database.

```csharp
[TearDown]
public Task TearDown()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous teardown.

### <a id="ONIONARCH_Tests_PersistenceTests_BulkCommandDbContextTests_UpdateWhereAsync_Should_ApplyConstantAndComputedSetters_ToMatchingRowsOnly"></a> UpdateWhereAsync\_Should\_ApplyConstantAndComputedSetters\_ToMatchingRowsOnly\(\)

Verifies that a set-based update applies both a constant and a row-relative setter, and only to
the rows its predicate matches.

```csharp
[Test]
public Task UpdateWhereAsync_Should_ApplyConstantAndComputedSetters_ToMatchingRowsOnly()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_BulkCommandDbContextTests_UpdateWhereAsync_Should_Throw_WhenNoPropertyIsSet"></a> UpdateWhereAsync\_Should\_Throw\_WhenNoPropertyIsSet\(\)

Verifies that an update declaring no assignments is rejected before any SQL is generated.

```csharp
[Test]
public Task UpdateWhereAsync_Should_Throw_WhenNoPropertyIsSet()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

