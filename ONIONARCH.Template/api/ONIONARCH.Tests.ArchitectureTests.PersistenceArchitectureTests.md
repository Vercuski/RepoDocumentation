# <a id="ONIONARCH_Tests_ArchitectureTests_PersistenceArchitectureTests"></a> Class PersistenceArchitectureTests

Namespace: [ONIONARCH.Tests.ArchitectureTests](ONIONARCH.Tests.ArchitectureTests.md)  
Assembly: ONIONARCH.Tests.dll  

Architecture fitness tests for the Persistence core and its provider-specific projects.

```csharp
[TestFixture]
public class PersistenceArchitectureTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PersistenceArchitectureTests](ONIONARCH.Tests.ArchitectureTests.PersistenceArchitectureTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_ArchitectureTests_PersistenceArchitectureTests_DatabaseProviderImplementations_Should_BeInternalAndSealed_System_Reflection_Assembly_"></a> DatabaseProviderImplementations\_Should\_BeInternalAndSealed\(Assembly\)

Verifies that [IDatabaseProvider](ONIONARCH.Persistence.Providers.IDatabaseProvider.md) implementations are internal and sealed. The
registration extension (<code>AddSqlServer</code> etc.) is a provider project's only public surface,
so hosts cannot construct a provider directly and bypass the registry.

```csharp
[TestCaseSource("ProviderAssemblies")]
public void DatabaseProviderImplementations_Should_BeInternalAndSealed(Assembly providerAssembly)
```

#### Parameters

`providerAssembly` [Assembly](https://learn.microsoft.com/dotnet/api/system.reflection.assembly)

The provider assembly under test.

### <a id="ONIONARCH_Tests_ArchitectureTests_PersistenceArchitectureTests_MySqlProvider_ShouldNot_ReferenceOracleMySqlAssemblies"></a> MySqlProvider\_ShouldNot\_ReferenceOracleMySqlAssemblies\(\)

Verifies that the MySQL provider references no Oracle MySQL assembly, keeping the platform on
a single ADO.NET driver (MySqlConnector).

```csharp
[Test]
public void MySqlProvider_ShouldNot_ReferenceOracleMySqlAssemblies()
```

### <a id="ONIONARCH_Tests_ArchitectureTests_PersistenceArchitectureTests_PersistenceCore_ShouldNot_ReferenceProviderProjects"></a> PersistenceCore\_ShouldNot\_ReferenceProviderProjects\(\)

Verifies that the Persistence core does not depend on any provider project; dependencies
point from the providers to the core, never the reverse.

```csharp
[Test]
public void PersistenceCore_ShouldNot_ReferenceProviderProjects()
```

### <a id="ONIONARCH_Tests_ArchitectureTests_PersistenceArchitectureTests_PersistenceCore_ShouldNot_ReferenceProviderSpecificAssemblies"></a> PersistenceCore\_ShouldNot\_ReferenceProviderSpecificAssemblies\(\)

Verifies that the Persistence core compiles against no provider-specific assembly, so any
platform can be dropped without touching it.

```csharp
[Test]
public void PersistenceCore_ShouldNot_ReferenceProviderSpecificAssemblies()
```

#### Remarks

The rule only sees references that survive into IL. A discarded <code>typeof(SqlConnection)</code>
is elided by the compiler and is not detected; a real use of the type is.

### <a id="ONIONARCH_Tests_ArchitectureTests_PersistenceArchitectureTests_ProviderProject_ShouldNot_ReferenceOtherProvidersOrOuterLayers_System_Reflection_Assembly_"></a> ProviderProject\_ShouldNot\_ReferenceOtherProvidersOrOuterLayers\(Assembly\)

Verifies that a provider project depends on neither a sibling provider nor an outer layer,
so each provider can be included or excluded independently.

```csharp
[TestCaseSource("ProviderAssemblies")]
public void ProviderProject_ShouldNot_ReferenceOtherProvidersOrOuterLayers(Assembly providerAssembly)
```

#### Parameters

`providerAssembly` [Assembly](https://learn.microsoft.com/dotnet/api/system.reflection.assembly)

The provider assembly under test.

### <a id="ONIONARCH_Tests_ArchitectureTests_PersistenceArchitectureTests_ProviderProject_Should_ContainExactlyOneDatabaseProvider_System_Reflection_Assembly_"></a> ProviderProject\_Should\_ContainExactlyOneDatabaseProvider\(Assembly\)

Verifies that each provider project implements exactly one [IDatabaseProvider](ONIONARCH.Persistence.Providers.IDatabaseProvider.md).

```csharp
[TestCaseSource("ProviderAssemblies")]
public void ProviderProject_Should_ContainExactlyOneDatabaseProvider(Assembly providerAssembly)
```

#### Parameters

`providerAssembly` [Assembly](https://learn.microsoft.com/dotnet/api/system.reflection.assembly)

The provider assembly under test.

