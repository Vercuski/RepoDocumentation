# <a id="ONIONARCH_Tests_InfrastructureTests_CorrelationIdIntegrationTests"></a> Class CorrelationIdIntegrationTests

Namespace: [ONIONARCH.Tests.InfrastructureTests](ONIONARCH.Tests.InfrastructureTests.md)  
Assembly: ONIONARCH.Tests.dll  

Boots the real ONIONARCH.Presentation.API host in-memory (via WebApplicationFactory) and
exercises it through an actual HttpClient, so this verifies the real Program.cs wiring —
including middleware order — rather than just the CorrelationIdMiddleware class in isolation.
Uses the /health endpoint, which answers (503, with its body) when no database is reachable, so
this test has no dependency on a real SQL Server/PostgreSQL/MySQL instance.

```csharp
[TestFixture]
public class CorrelationIdIntegrationTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CorrelationIdIntegrationTests](ONIONARCH.Tests.InfrastructureTests.CorrelationIdIntegrationTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_InfrastructureTests_CorrelationIdIntegrationTests_HealthEndpoint_Should_ReturnCorrelationIdResponseHeader"></a> HealthEndpoint\_Should\_ReturnCorrelationIdResponseHeader\(\)

Verifies that a request without an incoming correlation ID receives a newly generated GUID
in the [CorrelationIdMiddleware.HeaderName](ONIONARCH.Infrastructure.Correlation.CorrelationIdMiddleware.md#ONIONARCH_Infrastructure_Correlation_CorrelationIdMiddleware_HeaderName) response header.

```csharp
[Test]
public Task HealthEndpoint_Should_ReturnCorrelationIdResponseHeader()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_InfrastructureTests_CorrelationIdIntegrationTests_Requests_WithoutIncomingHeader_Should_GetADifferentCorrelationIdEachTime"></a> Requests\_WithoutIncomingHeader\_Should\_GetADifferentCorrelationIdEachTime\(\)

Verifies that successive requests without an incoming correlation ID each receive a
distinct ID.

```csharp
[Test]
public Task Requests_WithoutIncomingHeader_Should_GetADifferentCorrelationIdEachTime()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_InfrastructureTests_CorrelationIdIntegrationTests_SetUp"></a> SetUp\(\)

Per-test setup (currently empty; each test creates its own factory).

```csharp
[SetUp]
public void SetUp()
```

### <a id="ONIONARCH_Tests_InfrastructureTests_CorrelationIdIntegrationTests_TearDown"></a> TearDown\(\)

Per-test teardown (currently empty; factories are disposed by each test).

```csharp
[TearDown]
public void TearDown()
```

