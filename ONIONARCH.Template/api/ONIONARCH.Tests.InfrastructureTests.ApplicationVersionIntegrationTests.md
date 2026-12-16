# <a id="ONIONARCH_Tests_InfrastructureTests_ApplicationVersionIntegrationTests"></a> Class ApplicationVersionIntegrationTests

Namespace: [ONIONARCH.Tests.InfrastructureTests](ONIONARCH.Tests.InfrastructureTests.md)  
Assembly: ONIONARCH.Tests.dll  

Boots the real ONIONARCH.Presentation.API host in-memory and verifies the application version is
surfaced where callers can see it: the <code>/health</code> response and the OpenAPI document.
Neither endpoint touches the database.

```csharp
[TestFixture]
public class ApplicationVersionIntegrationTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ApplicationVersionIntegrationTests](ONIONARCH.Tests.InfrastructureTests.ApplicationVersionIntegrationTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_InfrastructureTests_ApplicationVersionIntegrationTests_HealthEndpoint_Should_ReportApplicationVersion"></a> HealthEndpoint\_Should\_ReportApplicationVersion\(\)

Verifies that the <code>/health</code> response body reports the semantic and informational versions.

```csharp
[Test]
public Task HealthEndpoint_Should_ReportApplicationVersion()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_InfrastructureTests_ApplicationVersionIntegrationTests_OpenApiDocument_Should_ReportApplicationVersion"></a> OpenApiDocument\_Should\_ReportApplicationVersion\(\)

Verifies that the OpenAPI document's <code>info.version</code> is the application's semantic version.

```csharp
[Test]
public Task OpenApiDocument_Should_ReportApplicationVersion()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

