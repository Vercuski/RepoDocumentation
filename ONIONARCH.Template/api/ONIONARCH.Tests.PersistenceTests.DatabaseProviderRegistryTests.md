# <a id="ONIONARCH_Tests_PersistenceTests_DatabaseProviderRegistryTests"></a> Class DatabaseProviderRegistryTests

Namespace: [ONIONARCH.Tests.PersistenceTests](ONIONARCH.Tests.PersistenceTests.md)  
Assembly: ONIONARCH.Tests.dll  

Unit tests for [DatabaseProviderRegistry](ONIONARCH.Persistence.Providers.DatabaseProviderRegistry.md) and the provider registration extensions.

```csharp
[TestFixture]
public class DatabaseProviderRegistryTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DatabaseProviderRegistryTests](ONIONARCH.Tests.PersistenceTests.DatabaseProviderRegistryTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_PersistenceTests_DatabaseProviderRegistryTests_Add_Should_Throw_WhenPlatformIsAlreadyRegistered_IgnoringCase"></a> Add\_Should\_Throw\_WhenPlatformIsAlreadyRegistered\_IgnoringCase\(\)

Verifies that registering a second provider for a platform key that differs only by case is rejected.

```csharp
[Test]
public void Add_Should_Throw_WhenPlatformIsAlreadyRegistered_IgnoringCase()
```

### <a id="ONIONARCH_Tests_PersistenceTests_DatabaseProviderRegistryTests_GetProvider_Should_ResolveRegisteredPlatform_CaseInsensitively"></a> GetProvider\_Should\_ResolveRegisteredPlatform\_CaseInsensitively\(\)

Verifies that a registered platform resolves regardless of the configured value's casing.

```csharp
[Test]
public void GetProvider_Should_ResolveRegisteredPlatform_CaseInsensitively()
```

### <a id="ONIONARCH_Tests_PersistenceTests_DatabaseProviderRegistryTests_GetProvider_Should_ThrowNotSupported_ListingRegisteredPlatforms_WhenPlatformIsUnregistered"></a> GetProvider\_Should\_ThrowNotSupported\_ListingRegisteredPlatforms\_WhenPlatformIsUnregistered\(\)

Verifies that an unregistered platform throws, and that the message names both the requested
platform and the registered ones so the misconfiguration is obvious.

```csharp
[Test]
public void GetProvider_Should_ThrowNotSupported_ListingRegisteredPlatforms_WhenPlatformIsUnregistered()
```

### <a id="ONIONARCH_Tests_PersistenceTests_DatabaseProviderRegistryTests_GetProvider_Should_ThrowNotSupported_WhenNoProvidersAreRegistered"></a> GetProvider\_Should\_ThrowNotSupported\_WhenNoProvidersAreRegistered\(\)

Verifies that resolving from an empty registry throws and reports that none are registered.

```csharp
[Test]
public void GetProvider_Should_ThrowNotSupported_WhenNoProvidersAreRegistered()
```

### <a id="ONIONARCH_Tests_PersistenceTests_DatabaseProviderRegistryTests_ProviderRegistrations_Should_ExposeTheConfiguredPlatformKeys"></a> ProviderRegistrations\_Should\_ExposeTheConfiguredPlatformKeys\(\)

Verifies the platform keys each provider registers. These keys are the contract with the
<code>DatabasePlatform</code> section of every host's appsettings.json; renaming one silently breaks
configuration.

```csharp
[Test]
public void ProviderRegistrations_Should_ExposeTheConfiguredPlatformKeys()
```

