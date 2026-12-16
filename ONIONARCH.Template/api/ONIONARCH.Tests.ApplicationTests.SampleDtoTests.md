# <a id="ONIONARCH_Tests_ApplicationTests_SampleDtoTests"></a> Class SampleDtoTests

Namespace: [ONIONARCH.Tests.ApplicationTests](ONIONARCH.Tests.ApplicationTests.md)  
Assembly: ONIONARCH.Tests.dll  

Unit tests for the sample slice's DTO mappings between API payloads and
[SampleEntityDefinition](ONIONARCH.Domain.Entities.SampleEntityDefinition.md).

```csharp
[TestFixture]
public class SampleDtoTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SampleDtoTests](ONIONARCH.Tests.ApplicationTests.SampleDtoTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_ApplicationTests_SampleDtoTests_BulkUpdateSampleRequestDto_Should_ExposeItsValues"></a> BulkUpdateSampleRequestDto\_Should\_ExposeItsValues\(\)

Verifies that the bulk-update payload exposes the keys and setter values it was built with.

```csharp
[Test]
public void BulkUpdateSampleRequestDto_Should_ExposeItsValues()
```

### <a id="ONIONARCH_Tests_ApplicationTests_SampleDtoTests_CreateSampleRequestDto_MapToDomain_Should_CopyEveryValue_AndLeaveTheKeyUnset"></a> CreateSampleRequestDto\_MapToDomain\_Should\_CopyEveryValue\_AndLeaveTheKeyUnset\(\)

Verifies that a create payload maps every value onto a new, unsaved entity.

```csharp
[Test]
public void CreateSampleRequestDto_MapToDomain_Should_CopyEveryValue_AndLeaveTheKeyUnset()
```

### <a id="ONIONARCH_Tests_ApplicationTests_SampleDtoTests_SampleDtoRecord_Create_Should_ProjectTheEntity"></a> SampleDtoRecord\_Create\_Should\_ProjectTheEntity\(\)

Verifies that the outbound DTO is populated from the entity, with the key carried by
[SampleDtoRecord.Id](ONIONARCH.Application.Contracts.Dtos.SampleDtoRecord.md#ONIONARCH_Application_Contracts_Dtos_SampleDtoRecord_Id).

```csharp
[Test]
public void SampleDtoRecord_Create_Should_ProjectTheEntity()
```

### <a id="ONIONARCH_Tests_ApplicationTests_SampleDtoTests_UpdateSampleRequestDto_MapToDomain_Should_CopyTheKeyAndEveryValue"></a> UpdateSampleRequestDto\_MapToDomain\_Should\_CopyTheKeyAndEveryValue\(\)

Verifies that an update payload maps its key and every value onto the entity.

```csharp
[Test]
public void UpdateSampleRequestDto_MapToDomain_Should_CopyTheKeyAndEveryValue()
```

