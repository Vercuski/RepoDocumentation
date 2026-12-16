# <a id="ONIONARCH_Tests_ArchitectureTests_InfrastructureArchitectureTests"></a> Class InfrastructureArchitectureTests

Namespace: [ONIONARCH.Tests.ArchitectureTests](ONIONARCH.Tests.ArchitectureTests.md)  
Assembly: ONIONARCH.Tests.dll  

Architecture fitness tests for the Infrastructure layer.

```csharp
[TestFixture]
public class InfrastructureArchitectureTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[InfrastructureArchitectureTests](ONIONARCH.Tests.ArchitectureTests.InfrastructureArchitectureTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_ArchitectureTests_InfrastructureArchitectureTests_InfrastructureAssembly_ShouldNot_ReferenceApplicationDomainPersistenceOrPresentation"></a> InfrastructureAssembly\_ShouldNot\_ReferenceApplicationDomainPersistenceOrPresentation\(\)

Verifies that the Infrastructure assembly does not depend on the Application, Domain,
Persistence, or Presentation layers.

```csharp
[Test]
public void InfrastructureAssembly_ShouldNot_ReferenceApplicationDomainPersistenceOrPresentation()
```

#### Remarks

Uses <code>HaveDependencyOnAny</code>, so a single reference to any one listed layer fails the test.
(<code>HaveDependencyOnAll</code> would only flag a type referencing every listed layer at once.)
The <code>ONIONARCH.Persistence</code> prefix also covers the provider-specific projects.

