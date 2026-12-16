# <a id="ONIONARCH_Tests_PersistenceTests_PersistenceRegistrationTests"></a> Class PersistenceRegistrationTests

Namespace: [ONIONARCH.Tests.PersistenceTests](ONIONARCH.Tests.PersistenceTests.md)  
Assembly: ONIONARCH.Tests.dll  

Tests for the startup validation in <code>AddPersistenceRegistrations</code>: a misconfigured database
platform must fail the host at startup with a message that says which CQRS side is wrong.

```csharp
[TestFixture]
public class PersistenceRegistrationTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PersistenceRegistrationTests](ONIONARCH.Tests.PersistenceTests.PersistenceRegistrationTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_PersistenceTests_PersistenceRegistrationTests_AddPersistenceRegistrations_Should_Throw_NamingTheSide_WhenAPlatformIsBlank"></a> AddPersistenceRegistrations\_Should\_Throw\_NamingTheSide\_WhenAPlatformIsBlank\(\)

Verifies that a missing platform value is reported the same way as an unknown one, rather than
surfacing as an unattributed argument exception.

```csharp
[Test]
public void AddPersistenceRegistrations_Should_Throw_NamingTheSide_WhenAPlatformIsBlank()
```

### <a id="ONIONARCH_Tests_PersistenceTests_PersistenceRegistrationTests_AddPersistenceRegistrations_Should_Throw_NamingTheSide_WhenAPlatformIsNotRegistered_System_String_System_String_System_String_"></a> AddPersistenceRegistrations\_Should\_Throw\_NamingTheSide\_WhenAPlatformIsNotRegistered\(string, string, string\)

Verifies that an unregistered platform on either side fails registration, naming the side and
the platforms that are registered.

```csharp
[TestCase("Oracle", "SQLite", "Query")]
[TestCase("SQLite", "Oracle", "Command")]
public void AddPersistenceRegistrations_Should_Throw_NamingTheSide_WhenAPlatformIsNotRegistered(string queryPlatform, string commandPlatform, string side)
```

#### Parameters

`queryPlatform` [string](https://learn.microsoft.com/dotnet/api/system.string)

The configured query-side platform.

`commandPlatform` [string](https://learn.microsoft.com/dotnet/api/system.string)

The configured command-side platform.

`side` [string](https://learn.microsoft.com/dotnet/api/system.string)

The side expected in the message.

### <a id="ONIONARCH_Tests_PersistenceTests_PersistenceRegistrationTests_AddPersistenceRegistrations_Should_Throw_WhenConfigureProvidersIsNull"></a> AddPersistenceRegistrations\_Should\_Throw\_WhenConfigureProvidersIsNull\(\)

Verifies that a null provider callback is rejected.

```csharp
[Test]
public void AddPersistenceRegistrations_Should_Throw_WhenConfigureProvidersIsNull()
```

### <a id="ONIONARCH_Tests_PersistenceTests_PersistenceRegistrationTests_AddPersistenceRegistrations_Should_Throw_WhenTheDatabasePlatformSectionIsMissing"></a> AddPersistenceRegistrations\_Should\_Throw\_WhenTheDatabasePlatformSectionIsMissing\(\)

Verifies that a missing <code>DatabasePlatform</code> section fails registration.

```csharp
[Test]
public void AddPersistenceRegistrations_Should_Throw_WhenTheDatabasePlatformSectionIsMissing()
```

