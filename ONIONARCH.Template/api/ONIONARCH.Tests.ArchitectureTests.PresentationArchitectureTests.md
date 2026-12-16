# <a id="ONIONARCH_Tests_ArchitectureTests_PresentationArchitectureTests"></a> Class PresentationArchitectureTests

Namespace: [ONIONARCH.Tests.ArchitectureTests](ONIONARCH.Tests.ArchitectureTests.md)  
Assembly: ONIONARCH.Tests.dll  

Architecture fitness tests for the API presentation layer, scoped to its controllers.

```csharp
[TestFixture]
public class PresentationArchitectureTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PresentationArchitectureTests](ONIONARCH.Tests.ArchitectureTests.PresentationArchitectureTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_ArchitectureTests_PresentationArchitectureTests_Controllers_ShouldNot_ReferenceDapperDirectly"></a> Controllers\_ShouldNot\_ReferenceDapperDirectly\(\)

Verifies that no controller depends on Dapper.

```csharp
[Test]
public void Controllers_ShouldNot_ReferenceDapperDirectly()
```

### <a id="ONIONARCH_Tests_ArchitectureTests_PresentationArchitectureTests_Controllers_ShouldNot_ReferencePersistenceDirectly"></a> Controllers\_ShouldNot\_ReferencePersistenceDirectly\(\)

Verifies that no controller depends on the Persistence layer.

```csharp
[Test]
public void Controllers_ShouldNot_ReferencePersistenceDirectly()
```

