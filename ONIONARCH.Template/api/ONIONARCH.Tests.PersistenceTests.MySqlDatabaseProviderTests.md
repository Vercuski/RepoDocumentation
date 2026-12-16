# <a id="ONIONARCH_Tests_PersistenceTests_MySqlDatabaseProviderTests"></a> Class MySqlDatabaseProviderTests

Namespace: [ONIONARCH.Tests.PersistenceTests](ONIONARCH.Tests.PersistenceTests.md)  
Assembly: ONIONARCH.Tests.dll  

Unit tests for the MySQL provider's registration and configuration. The provider type is internal,
so every test reaches it the way a host does: through <code>AddMySql</code> and the registry.

```csharp
[TestFixture]
public class MySqlDatabaseProviderTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MySqlDatabaseProviderTests](ONIONARCH.Tests.PersistenceTests.MySqlDatabaseProviderTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_PersistenceTests_MySqlDatabaseProviderTests_AddMySql_Should_Throw_WhenServerVersionIsInvalid"></a> AddMySql\_Should\_Throw\_WhenServerVersionIsInvalid\(\)

Verifies that registration fails at startup, naming the key and the bad value, when the
configured server version cannot be parsed.

```csharp
[Test]
public void AddMySql_Should_Throw_WhenServerVersionIsInvalid()
```

### <a id="ONIONARCH_Tests_PersistenceTests_MySqlDatabaseProviderTests_AddMySql_Should_Throw_WhenServerVersionIsMissing"></a> AddMySql\_Should\_Throw\_WhenServerVersionIsMissing\(\)

Verifies that registration fails at startup, naming the configuration key, when no server
version is configured.

```csharp
[Test]
public void AddMySql_Should_Throw_WhenServerVersionIsMissing()
```

### <a id="ONIONARCH_Tests_PersistenceTests_MySqlDatabaseProviderTests_MySqlProvider_Should_ConfigureEfCore_WithTheConfiguredServerVersion_System_String_"></a> MySqlProvider\_Should\_ConfigureEfCore\_WithTheConfiguredServerVersion\(string\)

Verifies that EF Core is configured with exactly the configured server version, for both MySQL
and MariaDB version strings, rather than an auto-detected or default one.

```csharp
[TestCase("8.4.0-mysql")]
[TestCase("11.4.2-mariadb")]
public void MySqlProvider_Should_ConfigureEfCore_WithTheConfiguredServerVersion(string serverVersion)
```

#### Parameters

`serverVersion` [string](https://learn.microsoft.com/dotnet/api/system.string)

The configured server version string.

### <a id="ONIONARCH_Tests_PersistenceTests_MySqlDatabaseProviderTests_MySqlProvider_Should_ReportBulkOperationsAsUnsupported"></a> MySqlProvider\_Should\_ReportBulkOperationsAsUnsupported\(\)

Verifies that entity-list bulk operations are reported as unsupported, since no EF Core 10
EFCore.BulkExtensions adapter exists for MySQL; the bulk port then fails fast instead of at the database.

```csharp
[Test]
public void MySqlProvider_Should_ReportBulkOperationsAsUnsupported()
```

### <a id="ONIONARCH_Tests_PersistenceTests_MySqlDatabaseProviderTests_MySqlProvider_Should_UseMySqlConnector_ForDapper"></a> MySqlProvider\_Should\_UseMySqlConnector\_ForDapper\(\)

Verifies that the Dapper path uses MySqlConnector, so the platform runs on a single ADO.NET
driver.

```csharp
[Test]
public void MySqlProvider_Should_UseMySqlConnector_ForDapper()
```

### <a id="ONIONARCH_Tests_PersistenceTests_MySqlDatabaseProviderTests_MySqlProvider_Should_UseMySqlConnector_ForEfCore"></a> MySqlProvider\_Should\_UseMySqlConnector\_ForEfCore\(\)

Verifies that the EF Core path uses MySqlConnector, so the platform runs on a single ADO.NET
driver.

```csharp
[Test]
public void MySqlProvider_Should_UseMySqlConnector_ForEfCore()
```

