# <a id="ONIONARCH_Tests_InfrastructureTests_CorrelationIdMiddlewareTests"></a> Class CorrelationIdMiddlewareTests

Namespace: [ONIONARCH.Tests.InfrastructureTests](ONIONARCH.Tests.InfrastructureTests.md)  
Assembly: ONIONARCH.Tests.dll  

Unit tests for [CorrelationIdMiddleware](ONIONARCH.Infrastructure.Correlation.CorrelationIdMiddleware.md) in isolation, using a
[DefaultHttpContext](https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.http.defaulthttpcontext) and a stub next delegate.

```csharp
[TestFixture]
public class CorrelationIdMiddlewareTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CorrelationIdMiddlewareTests](ONIONARCH.Tests.InfrastructureTests.CorrelationIdMiddlewareTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_InfrastructureTests_CorrelationIdMiddlewareTests_InvokeAsync_Should_ReuseIncomingCorrelationIdHeader_WhenPresent"></a> InvokeAsync\_Should\_ReuseIncomingCorrelationIdHeader\_WhenPresent\(\)

Verifies that an incoming correlation ID header is reused and echoed back unchanged.

```csharp
[Test]
public Task InvokeAsync_Should_ReuseIncomingCorrelationIdHeader_WhenPresent()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_InfrastructureTests_CorrelationIdMiddlewareTests_InvokeAsync_Should_SetResponseHeader_AndMakeIdAvailableDownstream"></a> InvokeAsync\_Should\_SetResponseHeader\_AndMakeIdAvailableDownstream\(\)

Verifies that, with no incoming header, the middleware generates a GUID, writes it to the
response header, and makes the same value visible to downstream code via
[CorrelationIdAccessor](ONIONARCH.Infrastructure.Correlation.CorrelationIdAccessor.md).

```csharp
[Test]
public Task InvokeAsync_Should_SetResponseHeader_AndMakeIdAvailableDownstream()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

