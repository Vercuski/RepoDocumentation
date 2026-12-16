# <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityDapperHandlerTests"></a> Class SampleEntityDapperHandlerTests

Namespace: [ONIONARCH.Tests.ApplicationTests](ONIONARCH.Tests.ApplicationTests.md)  
Assembly: ONIONARCH.Tests.dll  

Unit tests for the Dapper sample handlers, dispatched through the real [ISender](ONIONARCH.Application.Abstractions.ISender.md) and
pipeline with the repository ports faked.

```csharp
[TestFixture]
public class SampleEntityDapperHandlerTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SampleEntityDapperHandlerTests](ONIONARCH.Tests.ApplicationTests.SampleEntityDapperHandlerTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityDapperHandlerTests_Commands_Should_PropagateRepositoryExceptions"></a> Commands\_Should\_PropagateRepositoryExceptions\(\)

Verifies that a repository exception is not wrapped in a failed result: infrastructure failures
propagate to the global exception handler.

```csharp
[Test]
public Task Commands_Should_PropagateRepositoryExceptions()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityDapperHandlerTests_Create_Should_InsertThroughTheRepository_AndReturnRowsAffected"></a> Create\_Should\_InsertThroughTheRepository\_AndReturnRowsAffected\(\)

Verifies that create delegates to the repository and returns its row count.

```csharp
[Test]
public Task Create_Should_InsertThroughTheRepository_AndReturnRowsAffected()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityDapperHandlerTests_Delete_Should_DeleteThroughTheRepository_AndReturnRowsAffected_System_Int32_"></a> Delete\_Should\_DeleteThroughTheRepository\_AndReturnRowsAffected\(int\)

Verifies that delete delegates to the repository, and that a missing row is reported as a
successful zero-row delete rather than a failure.

```csharp
[TestCase(1)]
[TestCase(0)]
public Task Delete_Should_DeleteThroughTheRepository_AndReturnRowsAffected(int rowsAffected)
```

#### Parameters

`rowsAffected` [int](https://learn.microsoft.com/dotnet/api/system.int32)

The row count the repository reports.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityDapperHandlerTests_GetMultiple_Should_ReturnEveryEntityFromTheRepository"></a> GetMultiple\_Should\_ReturnEveryEntityFromTheRepository\(\)

Verifies that get-all returns exactly what the repository returns.

```csharp
[Test]
public Task GetMultiple_Should_ReturnEveryEntityFromTheRepository()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityDapperHandlerTests_GetSingle_Should_ReturnNotFound_WhenTheEntityDoesNotExist"></a> GetSingle\_Should\_ReturnNotFound\_WhenTheEntityDoesNotExist\(\)

Verifies that get-by-id reports a not-found failure when the repository finds nothing.

```csharp
[Test]
public Task GetSingle_Should_ReturnNotFound_WhenTheEntityDoesNotExist()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityDapperHandlerTests_GetSingle_Should_ReturnTheEntity_WhenItExists"></a> GetSingle\_Should\_ReturnTheEntity\_WhenItExists\(\)

Verifies that get-by-id returns the entity the repository finds.

```csharp
[Test]
public Task GetSingle_Should_ReturnTheEntity_WhenItExists()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityDapperHandlerTests_SetUp"></a> SetUp\(\)

Creates the fakes and the Application registrations.

```csharp
[SetUp]
public void SetUp()
```

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityDapperHandlerTests_TearDown"></a> TearDown\(\)

Disposes the scope and the container.

```csharp
[TearDown]
public Task TearDown()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous teardown.

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityDapperHandlerTests_Update_Should_UpdateThroughTheRepository_AndReturnRowsAffected"></a> Update\_Should\_UpdateThroughTheRepository\_AndReturnRowsAffected\(\)

Verifies that update delegates to the repository and returns its row count.

```csharp
[Test]
public Task Update_Should_UpdateThroughTheRepository_AndReturnRowsAffected()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

