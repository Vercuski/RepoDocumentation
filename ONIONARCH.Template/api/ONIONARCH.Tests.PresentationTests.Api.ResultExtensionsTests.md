# <a id="ONIONARCH_Tests_PresentationTests_Api_ResultExtensionsTests"></a> Class ResultExtensionsTests

Namespace: [ONIONARCH.Tests.PresentationTests.Api](ONIONARCH.Tests.PresentationTests.Api.md)  
Assembly: ONIONARCH.Tests.dll  

Unit tests for [ResultExtensions](ONIONARCH.Presentation.API.Extensions.ResultExtensions.md), the single mapping from [Result<T\>](ONIONARCH.Application.Abstractions.Result-1.md) to an
HTTP response used by every controller action.

```csharp
[TestFixture]
public class ResultExtensionsTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ResultExtensionsTests](ONIONARCH.Tests.PresentationTests.Api.ResultExtensionsTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_PresentationTests_Api_ResultExtensionsTests_SetUp"></a> SetUp\(\)

Creates the controller with request services attached.

```csharp
[SetUp]
public void SetUp()
```

### <a id="ONIONARCH_Tests_PresentationTests_Api_ResultExtensionsTests_ToActionResult_Should_MapEachFailureType_ToItsStatusCode_ONIONARCH_Application_Abstractions_ResultErrorType_System_Int32_"></a> ToActionResult\_Should\_MapEachFailureType\_ToItsStatusCode\(ResultErrorType, int\)

Verifies that each expected failure type maps to its HTTP status, with the error as the body.

```csharp
[TestCase(ResultErrorType.NotFound, 404)]
[TestCase(ResultErrorType.Validation, 400)]
[TestCase(ResultErrorType.Conflict, 409)]
public void ToActionResult_Should_MapEachFailureType_ToItsStatusCode(ResultErrorType errorType, int expectedStatus)
```

#### Parameters

`errorType` ResultErrorType

The failure type.

`expectedStatus` [int](https://learn.microsoft.com/dotnet/api/system.int32)

The status code it should produce.

### <a id="ONIONARCH_Tests_PresentationTests_Api_ResultExtensionsTests_ToActionResult_Should_ReturnOk_WithTheValue_OnSuccess"></a> ToActionResult\_Should\_ReturnOk\_WithTheValue\_OnSuccess\(\)

Verifies that a success becomes 200 OK carrying the value.

```csharp
[Test]
public void ToActionResult_Should_ReturnOk_WithTheValue_OnSuccess()
```

### <a id="ONIONARCH_Tests_PresentationTests_Api_ResultExtensionsTests_ToActionResult_Should_ReturnProblemDetails_ForAnUnknownErrorType"></a> ToActionResult\_Should\_ReturnProblemDetails\_ForAnUnknownErrorType\(\)

Verifies that an error type the switch does not know about falls back to a 500 problem-details
response carrying the error as its detail.

```csharp
[Test]
public void ToActionResult_Should_ReturnProblemDetails_ForAnUnknownErrorType()
```

### <a id="ONIONARCH_Tests_PresentationTests_Api_ResultExtensionsTests_ToActionResult_WithProjection_Should_NotProject_OnFailure"></a> ToActionResult\_WithProjection\_Should\_NotProject\_OnFailure\(\)

Verifies that the projecting overload maps failures without calling the projection.

```csharp
[Test]
public void ToActionResult_WithProjection_Should_NotProject_OnFailure()
```

### <a id="ONIONARCH_Tests_PresentationTests_Api_ResultExtensionsTests_ToActionResult_WithProjection_Should_ReturnNotFound_ForASuccessWithANullValue"></a> ToActionResult\_WithProjection\_Should\_ReturnNotFound\_ForASuccessWithANullValue\(\)

Documents current behavior: a success carrying a null value is not projected and falls through
to the error mapping. A successful result's [Result.ErrorType](ONIONARCH.Application.Abstractions.Result-1.md#ONIONARCH_Application_Abstractions_Result_1_ErrorType) is the enum default
([ResultErrorType.NotFound](ONIONARCH.Application.Abstractions.ResultErrorType.md)), so it becomes 404 with no body.

```csharp
[Test]
public void ToActionResult_WithProjection_Should_ReturnNotFound_ForASuccessWithANullValue()
```

### <a id="ONIONARCH_Tests_PresentationTests_Api_ResultExtensionsTests_ToActionResult_WithProjection_Should_ReturnOk_WithTheProjectedValue"></a> ToActionResult\_WithProjection\_Should\_ReturnOk\_WithTheProjectedValue\(\)

Verifies that the projecting overload returns 200 OK carrying the projected value.

```csharp
[Test]
public void ToActionResult_WithProjection_Should_ReturnOk_WithTheProjectedValue()
```

