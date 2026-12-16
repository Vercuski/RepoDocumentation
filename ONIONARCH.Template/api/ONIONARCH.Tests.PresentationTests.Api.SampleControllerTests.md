# <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests"></a> Class SampleControllerTests

Namespace: [ONIONARCH.Tests.PresentationTests.Api](ONIONARCH.Tests.PresentationTests.Api.md)  
Assembly: ONIONARCH.Tests.dll  

Unit tests for [SampleController](ONIONARCH.Presentation.API.Controllers.SampleController.md): each action must build the right request from its
input, dispatch it through [ISender](ONIONARCH.Application.Abstractions.ISender.md), and map the result to the right HTTP response.

```csharp
[TestFixture]
public class SampleControllerTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SampleControllerTests](ONIONARCH.Tests.PresentationTests.Api.SampleControllerTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests_BulkCreateEFCore_Should_SendEveryMappedEntity_AndReturnTheKeys"></a> BulkCreateEFCore\_Should\_SendEveryMappedEntity\_AndReturnTheKeys\(\)

Verifies that bulk create maps every payload and returns the generated keys.

```csharp
[Test]
public Task BulkCreateEFCore_Should_SendEveryMappedEntity_AndReturnTheKeys()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests_BulkDeleteEFCore_Should_SendTheKeys_AndMapFailures"></a> BulkDeleteEFCore\_Should\_SendTheKeys\_AndMapFailures\(\)

Verifies that bulk delete passes the keys through and maps a validation failure to 400.

```csharp
[Test]
public Task BulkDeleteEFCore_Should_SendTheKeys_AndMapFailures()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests_BulkUpdateEFCore_Should_SendTheKeysAndSetterValues_AndReturnOk"></a> BulkUpdateEFCore\_Should\_SendTheKeysAndSetterValues\_AndReturnOk\(\)

Verifies that bulk update passes the keys and setter values through unchanged.

```csharp
[Test]
public Task BulkUpdateEFCore_Should_SendTheKeysAndSetterValues_AndReturnOk()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests_BulkUpsertEFCore_Should_SendEveryMappedEntity_AndReturnOk"></a> BulkUpsertEFCore\_Should\_SendEveryMappedEntity\_AndReturnOk\(\)

Verifies that bulk upsert maps every payload, keys included.

```csharp
[Test]
public Task BulkUpsertEFCore_Should_SendEveryMappedEntity_AndReturnOk()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests_CreateDapper_Should_SendTheMappedEntity_AndReturnOk"></a> CreateDapper\_Should\_SendTheMappedEntity\_AndReturnOk\(\)

Verifies that create maps the payload onto the entity it sends and returns the count.

```csharp
[Test]
public Task CreateDapper_Should_SendTheMappedEntity_AndReturnOk()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests_CreateEFCore_Should_SendTheMappedEntity_AndReturnOk"></a> CreateEFCore\_Should\_SendTheMappedEntity\_AndReturnOk\(\)

Verifies that create maps the payload onto the entity it sends and returns the count.

```csharp
[Test]
public Task CreateEFCore_Should_SendTheMappedEntity_AndReturnOk()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests_DeleteDapper_Should_SendTheKey_AndReturnOk"></a> DeleteDapper\_Should\_SendTheKey\_AndReturnOk\(\)

Verifies that delete sends the key and returns the count.

```csharp
[Test]
public Task DeleteDapper_Should_SendTheKey_AndReturnOk()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests_DeleteEFCore_Should_LoadThenDeleteTheEntity_WhenItExists"></a> DeleteEFCore\_Should\_LoadThenDeleteTheEntity\_WhenItExists\(\)

Verifies that delete loads the entity first, then deletes exactly that entity.

```csharp
[Test]
public Task DeleteEFCore_Should_LoadThenDeleteTheEntity_WhenItExists()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests_DeleteEFCore_Should_MapTheLookupFailure_AndNotDelete_ONIONARCH_Application_Abstractions_ResultErrorType_System_Int32_"></a> DeleteEFCore\_Should\_MapTheLookupFailure\_AndNotDelete\(ResultErrorType, int\)

Verifies that when the lookup fails, delete maps that failure to its status code and never
sends the delete command.

```csharp
[TestCase(ResultErrorType.NotFound, 404)]
[TestCase(ResultErrorType.Validation, 400)]
[TestCase(ResultErrorType.Conflict, 409)]
[TestCase((ResultErrorType)999, 500)]
public Task DeleteEFCore_Should_MapTheLookupFailure_AndNotDelete(ResultErrorType errorType, int expectedStatus)
```

#### Parameters

`errorType` ResultErrorType

The lookup's failure type.

`expectedStatus` [int](https://learn.microsoft.com/dotnet/api/system.int32)

The expected status code.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests_GetDapper_Should_ReturnNotFound_WhenTheEntityDoesNotExist"></a> GetDapper\_Should\_ReturnNotFound\_WhenTheEntityDoesNotExist\(\)

Verifies that a missing entity becomes a 404.

```csharp
[Test]
public Task GetDapper_Should_ReturnNotFound_WhenTheEntityDoesNotExist()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests_GetDapper_Should_ReturnTheDto_WhenTheEntityExists"></a> GetDapper\_Should\_ReturnTheDto\_WhenTheEntityExists\(\)

Verifies that a found entity is returned as a 200 with its DTO.

```csharp
[Test]
public Task GetDapper_Should_ReturnTheDto_WhenTheEntityExists()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests_GetEFCore_Should_ReturnNotFound_WhenTheEntityDoesNotExist"></a> GetEFCore\_Should\_ReturnNotFound\_WhenTheEntityDoesNotExist\(\)

Verifies that a missing entity becomes a 404 carrying the error.

```csharp
[Test]
public Task GetEFCore_Should_ReturnNotFound_WhenTheEntityDoesNotExist()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests_GetEFCore_Should_ReturnTheDto_WhenTheEntityExists"></a> GetEFCore\_Should\_ReturnTheDto\_WhenTheEntityExists\(\)

Verifies that a found entity is returned as a 200 with its DTO.

```csharp
[Test]
public Task GetEFCore_Should_ReturnTheDto_WhenTheEntityExists()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests_SetUp"></a> SetUp\(\)

Creates the controller over a fresh stub sender.

```csharp
[SetUp]
public void SetUp()
```

### <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests_UpdateDapper_Should_SendTheMappedEntity_AndReturnOk"></a> UpdateDapper\_Should\_SendTheMappedEntity\_AndReturnOk\(\)

Verifies that update maps the payload, including its key, onto the entity it sends.

```csharp
[Test]
public Task UpdateDapper_Should_SendTheMappedEntity_AndReturnOk()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_Api_SampleControllerTests_UpdateEFCore_Should_SendTheMappedEntity_AndReturnOk"></a> UpdateEFCore\_Should\_SendTheMappedEntity\_AndReturnOk\(\)

Verifies that update maps the payload, including its key, onto the entity it sends.

```csharp
[Test]
public Task UpdateEFCore_Should_SendTheMappedEntity_AndReturnOk()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

