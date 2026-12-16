# <a id="ONIONARCH_Tests_ArchitectureTests_DomainArchitectureTests"></a> Class DomainArchitectureTests

Namespace: [ONIONARCH.Tests.ArchitectureTests](ONIONARCH.Tests.ArchitectureTests.md)  
Assembly: ONIONARCH.Tests.dll  

Architecture fitness tests for the Domain layer, the innermost ring of the onion.

```csharp
[TestFixture]
public class DomainArchitectureTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DomainArchitectureTests](ONIONARCH.Tests.ArchitectureTests.DomainArchitectureTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_ArchitectureTests_DomainArchitectureTests_DomainAssembly_ShouldNot_ReferenceAnyOtherProjects"></a> DomainAssembly\_ShouldNot\_ReferenceAnyOtherProjects\(\)

Verifies that no type in the Domain assembly depends on any outer layer or on the tests.

```csharp
[Test]
public void DomainAssembly_ShouldNot_ReferenceAnyOtherProjects()
```

#### Remarks

Uses <code>HaveDependencyOnAny</code>, so a single reference to any one listed namespace fails the
test. (<code>HaveDependencyOnAll</code> would only flag a type referencing every listed namespace at
once.) NetArchTest matches dependencies by namespace prefix, so the names must be fully
qualified: an unqualified <code>"Application"</code> never matches <code>ONIONARCH.Application</code>.
The <code>ONIONARCH.Persistence</code> prefix also covers the provider-specific projects.

### <a id="ONIONARCH_Tests_ArchitectureTests_DomainArchitectureTests_DomainEntities_Should_InheritFromTheEntityTypeAndBeSealed"></a> DomainEntities\_Should\_InheritFromTheEntityTypeAndBeSealed\(\)

Verifies that every type in <code>ONIONARCH.Domain.Entities</code> inherits from
[Entity](ONIONARCH.Domain.Abstractions.Entity.md) and is sealed.

```csharp
[Test]
public void DomainEntities_Should_InheritFromTheEntityTypeAndBeSealed()
```

### <a id="ONIONARCH_Tests_ArchitectureTests_DomainArchitectureTests_OptionsEntities_Should_InheritFromTheBaseConfigTypeAndBeSealed"></a> OptionsEntities\_Should\_InheritFromTheBaseConfigTypeAndBeSealed\(\)

Verifies that every type in <code>ONIONARCH.Domain.Options</code> implements
[IBaseOptionsConfig](ONIONARCH.Domain.Abstractions.IBaseOptionsConfig.md) and is sealed.

```csharp
[Test]
public void OptionsEntities_Should_InheritFromTheBaseConfigTypeAndBeSealed()
```

#### Remarks

The options types currently live in <code>ONIONARCH.Persistence.Options</code>, so this test matches
no types and passes vacuously.

