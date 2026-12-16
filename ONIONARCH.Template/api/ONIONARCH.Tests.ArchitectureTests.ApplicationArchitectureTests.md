# <a id="ONIONARCH_Tests_ArchitectureTests_ApplicationArchitectureTests"></a> Class ApplicationArchitectureTests

Namespace: [ONIONARCH.Tests.ArchitectureTests](ONIONARCH.Tests.ArchitectureTests.md)  
Assembly: ONIONARCH.Tests.dll  

Architecture fitness tests for the Application layer: handler shape rules and the ban on
referencing persistence technologies (Dapper, EF Core) directly.

```csharp
[TestFixture]
public class ApplicationArchitectureTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ApplicationArchitectureTests](ONIONARCH.Tests.ArchitectureTests.ApplicationArchitectureTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_ArchitectureTests_ApplicationArchitectureTests_ApplicationAssembly_ShouldNot_ReferenceDapper"></a> ApplicationAssembly\_ShouldNot\_ReferenceDapper\(\)

Verifies that no type in the Application assembly depends on Dapper.

```csharp
[Test]
public void ApplicationAssembly_ShouldNot_ReferenceDapper()
```

### <a id="ONIONARCH_Tests_ArchitectureTests_ApplicationArchitectureTests_ApplicationAssembly_ShouldNot_ReferenceEntityFrameworkCore"></a> ApplicationAssembly\_ShouldNot\_ReferenceEntityFrameworkCore\(\)

Verifies that no type in the Application assembly depends on EF Core, keeping the
persistence ports free of EF Core types.

```csharp
[Test]
public void ApplicationAssembly_ShouldNot_ReferenceEntityFrameworkCore()
```

### <a id="ONIONARCH_Tests_ArchitectureTests_ApplicationArchitectureTests_ApplicationEntityCommandHandlers_Should_DependOnACommandSidePort"></a> ApplicationEntityCommandHandlers\_Should\_DependOnACommandSidePort\(\)

Verifies that every command handler under <code>Actions.*.Commands</code> is sealed and takes a
command-side persistence abstraction in its constructor
(see [ONIONARCH.Tests.ArchitectureTests.CustomRules.CommandHandlerMustDependOnCommandPort](ONIONARCH.Tests.ArchitectureTests.md)).

```csharp
[Test]
public void ApplicationEntityCommandHandlers_Should_DependOnACommandSidePort()
```

### <a id="ONIONARCH_Tests_ArchitectureTests_ApplicationArchitectureTests_ApplicationEntityQueryHandlers_Should_DependOnAQuerySidePort"></a> ApplicationEntityQueryHandlers\_Should\_DependOnAQuerySidePort\(\)

Verifies that every query handler under <code>Actions.*.Queries</code> is sealed and takes a
query-side persistence abstraction in its constructor
(see [ONIONARCH.Tests.ArchitectureTests.CustomRules.QueryHandlerMustDependOnQueryPort](ONIONARCH.Tests.ArchitectureTests.md)).

```csharp
[Test]
public void ApplicationEntityQueryHandlers_Should_DependOnAQuerySidePort()
```

