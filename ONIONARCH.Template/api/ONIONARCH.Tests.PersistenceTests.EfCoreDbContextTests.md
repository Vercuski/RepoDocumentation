# <a id="ONIONARCH_Tests_PersistenceTests_EfCoreDbContextTests"></a> Class EfCoreDbContextTests

Namespace: [ONIONARCH.Tests.PersistenceTests](ONIONARCH.Tests.PersistenceTests.md)  
Assembly: ONIONARCH.Tests.dll  

Tests for [CommandDbContext](ONIONARCH.Persistence.Contexts.CommandDbContext.md) and [QueryDbContext](ONIONARCH.Persistence.Contexts.QueryDbContext.md) through their Application
ports ([ICommandDbContext](ONIONARCH.Application.Abstractions.Context.ICommandDbContext.md), [IUnitOfWork](ONIONARCH.Application.Abstractions.IUnitOfWork.md), [IQueryDbContext](ONIONARCH.Application.Abstractions.Context.IQueryDbContext.md)),
against an in-memory SQLite database.

```csharp
[TestFixture]
public class EfCoreDbContextTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[EfCoreDbContextTests](ONIONARCH.Tests.PersistenceTests.EfCoreDbContextTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_PersistenceTests_EfCoreDbContextTests_Alter_Should_PersistADetachedEntitysValues"></a> Alter\_Should\_PersistADetachedEntitysValues\(\)

Verifies that a detached entity staged with Alter overwrites the stored row.

```csharp
[Test]
public Task Alter_Should_PersistADetachedEntitysValues()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_EfCoreDbContextTests_Delete_Should_RemoveTheRow"></a> Delete\_Should\_RemoveTheRow\(\)

Verifies that a detached entity staged with Delete removes the stored row.

```csharp
[Test]
public Task Delete_Should_RemoveTheRow()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_EfCoreDbContextTests_ExecuteSqlAsync_Should_RunParameterizedSql_Immediately"></a> ExecuteSqlAsync\_Should\_RunParameterizedSql\_Immediately\(\)

Verifies that raw SQL runs immediately with its parameters and reports rows affected.

```csharp
[Test]
public Task ExecuteSqlAsync_Should_RunParameterizedSql_Immediately()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_EfCoreDbContextTests_Insert_And_InsertRange_Should_StageRows_UntilSaveChanges"></a> Insert\_And\_InsertRange\_Should\_StageRows\_UntilSaveChanges\(\)

Verifies that staged inserts are written only when changes are saved.

```csharp
[Test]
public Task Insert_And_InsertRange_Should_StageRows_UntilSaveChanges()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_EfCoreDbContextTests_QueryDbContext_Should_FilterAndMaterialize_ThroughThePort"></a> QueryDbContext\_Should\_FilterAndMaterialize\_ThroughThePort\(\)

Verifies that the query port filters and materializes with SingleOrDefault semantics.

```csharp
[Test]
public Task QueryDbContext_Should_FilterAndMaterialize_ThroughThePort()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_EfCoreDbContextTests_QueryDbContext_Should_NotTrackQueriedEntities"></a> QueryDbContext\_Should\_NotTrackQueriedEntities\(\)

Verifies that the query context does not track what it reads, since nothing read on the query
side is ever saved back through it.

```csharp
[Test]
public Task QueryDbContext_Should_NotTrackQueriedEntities()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_EfCoreDbContextTests_QueryDbContext_SingleOrDefaultAsync_Should_Throw_WhenTheQueryMatchesMoreThanOneRow"></a> QueryDbContext\_SingleOrDefaultAsync\_Should\_Throw\_WhenTheQueryMatchesMoreThanOneRow\(\)

Verifies that the query port surfaces SingleOrDefault's failure for an ambiguous query.

```csharp
[Test]
public Task QueryDbContext_SingleOrDefaultAsync_Should_Throw_WhenTheQueryMatchesMoreThanOneRow()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_EfCoreDbContextTests_SetUp"></a> SetUp\(\)

Creates a fresh in-memory database with the EF Core schema.

```csharp
[SetUp]
public Task SetUp()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous setup.

### <a id="ONIONARCH_Tests_PersistenceTests_EfCoreDbContextTests_TearDown"></a> TearDown\(\)

Disposes the in-memory database.

```csharp
[TearDown]
public Task TearDown()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous teardown.

### <a id="ONIONARCH_Tests_PersistenceTests_EfCoreDbContextTests_UnitOfWork_Should_DiscardChanges_WhenTheTransactionIsRolledBack"></a> UnitOfWork\_Should\_DiscardChanges\_WhenTheTransactionIsRolledBack\(\)

Verifies that work saved inside a rolled-back unit-of-work transaction is discarded.

```csharp
[Test]
public Task UnitOfWork_Should_DiscardChanges_WhenTheTransactionIsRolledBack()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_EfCoreDbContextTests_UnitOfWork_Should_PersistChanges_WhenTheTransactionIsCommitted"></a> UnitOfWork\_Should\_PersistChanges\_WhenTheTransactionIsCommitted\(\)

Verifies that work saved inside a committed unit-of-work transaction is persisted.

```csharp
[Test]
public Task UnitOfWork_Should_PersistChanges_WhenTheTransactionIsCommitted()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

