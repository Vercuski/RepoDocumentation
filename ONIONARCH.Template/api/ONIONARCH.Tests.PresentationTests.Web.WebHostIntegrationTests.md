# <a id="ONIONARCH_Tests_PresentationTests_Web_WebHostIntegrationTests"></a> Class WebHostIntegrationTests

Namespace: [ONIONARCH.Tests.PresentationTests.Web](ONIONARCH.Tests.PresentationTests.Web.md)  
Assembly: ONIONARCH.Tests.dll  

Boots the real ONIONARCH.Presentation.Web host in memory and requests its pages, verifying the
Program.cs wiring end to end: the layers register, the middleware pipeline runs, and the Razor
components prerender. No page touches the database, so no database server is needed.

```csharp
[TestFixture]
public class WebHostIntegrationTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[WebHostIntegrationTests](ONIONARCH.Tests.PresentationTests.Web.WebHostIntegrationTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_PresentationTests_Web_WebHostIntegrationTests_ErrorPage_Should_Render_WithARequestId"></a> ErrorPage\_Should\_Render\_WithARequestId\(\)

Verifies that the error page renders and shows the failing request's ID.

```csharp
[Test]
public Task ErrorPage_Should_Render_WithARequestId()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_Web_WebHostIntegrationTests_HomePage_Should_Render_WithACorrelationIdHeader_System_String_"></a> HomePage\_Should\_Render\_WithACorrelationIdHeader\(string\)

Verifies that the home page prerenders through the layout and MudBlazor providers, and that the
correlation ID middleware runs for page requests.

```csharp
[TestCase("Development")]
[TestCase("Production")]
public Task HomePage_Should_Render_WithACorrelationIdHeader(string environment)
```

#### Parameters

`environment` [string](https://learn.microsoft.com/dotnet/api/system.string)

The hosting environment (Production also exercises the HSTS branch).

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

