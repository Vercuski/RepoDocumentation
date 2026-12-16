# <a id="ONIONARCH_Tests_PersistenceTests_SampleEntityDapperRepositoryTests"></a> Class SampleEntityDapperRepositoryTests

Namespace: [ONIONARCH.Tests.PersistenceTests](ONIONARCH.Tests.PersistenceTests.md)  
Assembly: ONIONARCH.Tests.dll  

Tests for the Dapper sample repositories, running their real SQL against an in-memory SQLite
<code>SampleTable</code> through the real connection factories.

```csharp
[TestFixture]
public class SampleEntityDapperRepositoryTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SampleEntityDapperRepositoryTests](ONIONARCH.Tests.PersistenceTests.SampleEntityDapperRepositoryTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_PersistenceTests_SampleEntityDapperRepositoryTests_Commands_Should_HonorCancellation"></a> Commands\_Should\_HonorCancellation\(\)

Verifies that an already-cancelled token stops the command before it runs.

```csharp
[Test]
public Task Commands_Should_HonorCancellation()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_SampleEntityDapperRepositoryTests_CreateAsync_Should_InsertARow_ThatGetByIdReadsBack"></a> CreateAsync\_Should\_InsertARow\_ThatGetByIdReadsBack\(\)

Verifies that create inserts a row that reads back with every value intact.

```csharp
[Test]
public Task CreateAsync_Should_InsertARow_ThatGetByIdReadsBack()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_SampleEntityDapperRepositoryTests_DeleteAsync_Should_RemoveOnlyTheMatchingRow"></a> DeleteAsync\_Should\_RemoveOnlyTheMatchingRow\(\)

Verifies that delete removes only the row with the key, and reports zero for a missing one.

```csharp
[Test]
public Task DeleteAsync_Should_RemoveOnlyTheMatchingRow()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_SampleEntityDapperRepositoryTests_GetAllAsync_Should_ReturnAnEmptyList_WhenTheTableIsEmpty"></a> GetAllAsync\_Should\_ReturnAnEmptyList\_WhenTheTableIsEmpty\(\)

Verifies that get-all returns an empty list, not null, for an empty table.

```csharp
[Test]
public Task GetAllAsync_Should_ReturnAnEmptyList_WhenTheTableIsEmpty()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_SampleEntityDapperRepositoryTests_GetAllAsync_Should_ReturnEveryRow"></a> GetAllAsync\_Should\_ReturnEveryRow\(\)

Verifies that get-all returns every row.

```csharp
[Test]
public Task GetAllAsync_Should_ReturnEveryRow()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_SampleEntityDapperRepositoryTests_GetByIdAsync_Should_ReturnNull_WhenNoRowHasTheKey"></a> GetByIdAsync\_Should\_ReturnNull\_WhenNoRowHasTheKey\(\)

Verifies that get-by-id returns null for a missing key.

```csharp
[Test]
public Task GetByIdAsync_Should_ReturnNull_WhenNoRowHasTheKey()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_SampleEntityDapperRepositoryTests_SetUp"></a> SetUp\(\)

Creates a fresh in-memory database with the table the repositories expect.

```csharp
[SetUp]
public Task SetUp()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous setup.

### <a id="ONIONARCH_Tests_PersistenceTests_SampleEntityDapperRepositoryTests_TearDown"></a> TearDown\(\)

Disposes the in-memory database.

```csharp
[TearDown]
public Task TearDown()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous teardown.

### <a id="ONIONARCH_Tests_PersistenceTests_SampleEntityDapperRepositoryTests_UpdateAsync_Should_ReportZeroRows_WhenNoRowHasTheKey"></a> UpdateAsync\_Should\_ReportZeroRows\_WhenNoRowHasTheKey\(\)

Verifies that update reports zero rows for a missing key.

```csharp
[Test]
public Task UpdateAsync_Should_ReportZeroRows_WhenNoRowHasTheKey()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_SampleEntityDapperRepositoryTests_UpdateAsync_Should_RewriteOnlyTheMatchingRow"></a> UpdateAsync\_Should\_RewriteOnlyTheMatchingRow\(\)

Verifies that update rewrites only the row with the entity's key.

```csharp
[Test]
public Task UpdateAsync_Should_RewriteOnlyTheMatchingRow()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

