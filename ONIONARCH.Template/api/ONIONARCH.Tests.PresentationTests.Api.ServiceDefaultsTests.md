# <a id="ONIONARCH_Tests_PresentationTests_Api_ServiceDefaultsTests"></a> Class ServiceDefaultsTests

Namespace: [ONIONARCH.Tests.PresentationTests.Api](ONIONARCH.Tests.PresentationTests.Api.md)  
Assembly: ONIONARCH.Tests.dll  

Boots the real ONIONARCH.Presentation.API host in memory and verifies that it uses the Aspire service
defaults. Neither test touches the database.

```csharp
[TestFixture]
public class ServiceDefaultsTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ServiceDefaultsTests](ONIONARCH.Tests.PresentationTests.Api.ServiceDefaultsTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_PresentationTests_Api_ServiceDefaultsTests_AliveEndpoint_Should_BeHealthy"></a> AliveEndpoint\_Should\_BeHealthy\(\)

Verifies that <code>/alive</code> answers 200 whatever the health checks report.

```csharp
[Test]
public Task AliveEndpoint_Should_BeHealthy()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_Api_ServiceDefaultsTests_Host_Should_LogToOpenTelemetry"></a> Host\_Should\_LogToOpenTelemetry\(\)

Verifies that the host logs to OpenTelemetry. This fails if <code>AddServiceDefaults()</code> runs
before <code>AddInfrastructureRegistration()</code>, which clears the logging providers.

```csharp
[Test]
public void Host_Should_LogToOpenTelemetry()
```

