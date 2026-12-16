# <a id="ONIONARCH_Tests_InfrastructureTests_GlobalExceptionHandlerTests"></a> Class GlobalExceptionHandlerTests

Namespace: [ONIONARCH.Tests.InfrastructureTests](ONIONARCH.Tests.InfrastructureTests.md)  
Assembly: ONIONARCH.Tests.dll  

Unit tests for [GlobalExceptionHandler](ONIONARCH.Infrastructure.Exceptions.GlobalExceptionHandler.md).

```csharp
[TestFixture]
public class GlobalExceptionHandlerTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GlobalExceptionHandlerTests](ONIONARCH.Tests.InfrastructureTests.GlobalExceptionHandlerTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_InfrastructureTests_GlobalExceptionHandlerTests_TryHandleAsync_Should_IncludeCorrelationId_InProblemDetailsResponse"></a> TryHandleAsync\_Should\_IncludeCorrelationId\_InProblemDetailsResponse\(\)

Verifies that the handler reports the exception as handled, sets a 500 status, and writes
the current correlation ID as a top-level <code>correlationId</code> member of the problem details body.

```csharp
[Test]
public Task TryHandleAsync_Should_IncludeCorrelationId_InProblemDetailsResponse()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

