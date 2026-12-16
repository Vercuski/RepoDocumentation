# <a id="ONIONARCH_Tests_PresentationTests_Web_ComponentTests"></a> Class ComponentTests

Namespace: [ONIONARCH.Tests.PresentationTests.Web](ONIONARCH.Tests.PresentationTests.Web.md)  
Assembly: ONIONARCH.Tests.dll  

bUnit tests for the Web host's Razor components, rendered in-process so their code-behind
(event handlers, initialization) runs without a browser.

```csharp
[TestFixture]
public class ComponentTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ComponentTests](ONIONARCH.Tests.PresentationTests.Web.ComponentTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_PresentationTests_Web_ComponentTests_ErrorPage_Should_OmitTheRequestId_WhenNoneIsAvailable"></a> ErrorPage\_Should\_OmitTheRequestId\_WhenNoneIsAvailable\(\)

Verifies that the error page omits the request ID when none is available.

```csharp
[Test]
public void ErrorPage_Should_OmitTheRequestId_WhenNoneIsAvailable()
```

### <a id="ONIONARCH_Tests_PresentationTests_Web_ComponentTests_ErrorPage_Should_ShowTheTraceIdentifier_WhenThereIsNoActivity"></a> ErrorPage\_Should\_ShowTheTraceIdentifier\_WhenThereIsNoActivity\(\)

Verifies that the error page shows the HTTP context's trace identifier when there is no activity.

```csharp
[Test]
public void ErrorPage_Should_ShowTheTraceIdentifier_WhenThereIsNoActivity()
```

### <a id="ONIONARCH_Tests_PresentationTests_Web_ComponentTests_HomePage_Buttons_Should_EachLogAtTheirLevel"></a> HomePage\_Buttons\_Should\_EachLogAtTheirLevel\(\)

Verifies that each home page button writes one entry at its log level, and that the error button
logs the caught exception.

```csharp
[Test]
public void HomePage_Buttons_Should_EachLogAtTheirLevel()
```

### <a id="ONIONARCH_Tests_PresentationTests_Web_ComponentTests_MyMudProviders_Should_ConfigureTheSnackbarDefaults"></a> MyMudProviders\_Should\_ConfigureTheSnackbarDefaults\(\)

Verifies that the providers component applies the app-wide snackbar defaults.

```csharp
[Test]
public void MyMudProviders_Should_ConfigureTheSnackbarDefaults()
```

### <a id="ONIONARCH_Tests_PresentationTests_Web_ComponentTests_MyMudThemeProvider_Should_RenderWithTheAppTheme"></a> MyMudThemeProvider\_Should\_RenderWithTheAppTheme\(\)

Verifies that the theme uses the same primary and app bar colors in both palettes.

```csharp
[Test]
public void MyMudThemeProvider_Should_RenderWithTheAppTheme()
```

### <a id="ONIONARCH_Tests_PresentationTests_Web_ComponentTests_SetUp"></a> SetUp\(\)

Creates a context with MudBlazor's services and a recording logger.

```csharp
[SetUp]
public void SetUp()
```

### <a id="ONIONARCH_Tests_PresentationTests_Web_ComponentTests_TearDown"></a> TearDown\(\)

Disposes the context.

```csharp
[TearDown]
public Task TearDown()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous teardown.

