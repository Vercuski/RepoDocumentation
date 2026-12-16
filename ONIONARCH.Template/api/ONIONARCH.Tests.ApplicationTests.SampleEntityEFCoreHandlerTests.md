# <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityEFCoreHandlerTests"></a> Class SampleEntityEFCoreHandlerTests

Namespace: [ONIONARCH.Tests.ApplicationTests](ONIONARCH.Tests.ApplicationTests.md)  
Assembly: ONIONARCH.Tests.dll  

Unit tests for the single-entity EF Core sample handlers, dispatched through the real
[ISender](ONIONARCH.Application.Abstractions.ISender.md) and pipeline with the context ports faked. (The bulk handlers run against a
real database in <code>BulkCommandDbContextTests</code>.)

```csharp
[TestFixture]
public class SampleEntityEFCoreHandlerTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SampleEntityEFCoreHandlerTests](ONIONARCH.Tests.ApplicationTests.SampleEntityEFCoreHandlerTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityEFCoreHandlerTests_Commands_Should_PropagateSaveExceptions"></a> Commands\_Should\_PropagateSaveExceptions\(\)

Verifies that a save failure is not wrapped in a failed result: infrastructure failures
propagate to the global exception handler.

```csharp
[Test]
public Task Commands_Should_PropagateSaveExceptions()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityEFCoreHandlerTests_Create_Should_InsertThenSave_AndReturnTheSavedCount"></a> Create\_Should\_InsertThenSave\_AndReturnTheSavedCount\(\)

Verifies that create stages the entity, then saves, and returns the saved count.

```csharp
[Test]
public Task Create_Should_InsertThenSave_AndReturnTheSavedCount()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityEFCoreHandlerTests_Delete_Should_DeleteThenSave_AndReturnTheSavedCount"></a> Delete\_Should\_DeleteThenSave\_AndReturnTheSavedCount\(\)

Verifies that delete stages the entity, then saves, and returns the saved count.

```csharp
[Test]
public Task Delete_Should_DeleteThenSave_AndReturnTheSavedCount()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityEFCoreHandlerTests_GetMultiple_Should_MaterializeTheWholeSet"></a> GetMultiple\_Should\_MaterializeTheWholeSet\(\)

Verifies that get-all materializes the whole set with the caller's token.

```csharp
[Test]
public Task GetMultiple_Should_MaterializeTheWholeSet()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityEFCoreHandlerTests_GetSingle_Should_FilterOnTheKey_AndReturnTheMatch"></a> GetSingle\_Should\_FilterOnTheKey\_AndReturnTheMatch\(\)

Verifies that get-by-id filters the set on the requested key and returns the match. The faked
<code>SingleOrDefaultAsync</code> evaluates the handler's query in memory, so the filter itself is tested.

```csharp
[Test]
public Task GetSingle_Should_FilterOnTheKey_AndReturnTheMatch()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityEFCoreHandlerTests_GetSingle_Should_ReturnNotFound_WhenNoEntityHasTheKey"></a> GetSingle\_Should\_ReturnNotFound\_WhenNoEntityHasTheKey\(\)

Verifies that get-by-id reports a not-found failure when no entity has the key.

```csharp
[Test]
public Task GetSingle_Should_ReturnNotFound_WhenNoEntityHasTheKey()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityEFCoreHandlerTests_SetUp"></a> SetUp\(\)

Creates the fakes and the Application registrations.

```csharp
[SetUp]
public void SetUp()
```

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityEFCoreHandlerTests_TearDown"></a> TearDown\(\)

Disposes the scope, the container, and the token source.

```csharp
[TearDown]
public Task TearDown()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous teardown.

### <a id="ONIONARCH_Tests_ApplicationTests_SampleEntityEFCoreHandlerTests_Update_Should_AlterThenSave_AndReturnTheSavedCount"></a> Update\_Should\_AlterThenSave\_AndReturnTheSavedCount\(\)

Verifies that update stages the entity, then saves, and returns the saved count.

```csharp
[Test]
public Task Update_Should_AlterThenSave_AndReturnTheSavedCount()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

