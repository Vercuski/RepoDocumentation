# <a id="ONIONARCH_Tests_PersistenceTests_PostgreSqlDatabaseProviderTests"></a> Class PostgreSqlDatabaseProviderTests

Namespace: [ONIONARCH.Tests.PersistenceTests](ONIONARCH.Tests.PersistenceTests.md)  
Assembly: ONIONARCH.Tests.dll  

Unit tests for the PostgreSQL provider. The provider type is internal, so every test reaches it the
way a host does: through <code>AddPostgreSql</code> and the registry.

```csharp
[TestFixture]
public class PostgreSqlDatabaseProviderTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PostgreSqlDatabaseProviderTests](ONIONARCH.Tests.PersistenceTests.PostgreSqlDatabaseProviderTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_PersistenceTests_PostgreSqlDatabaseProviderTests_AddPostgreSql_Should_RegisterTheProvider_UnderItsPlatformKey"></a> AddPostgreSql\_Should\_RegisterTheProvider\_UnderItsPlatformKey\(\)

Verifies that registration adds the provider under the documented configuration key.

```csharp
[Test]
public void AddPostgreSql_Should_RegisterTheProvider_UnderItsPlatformKey()
```

### <a id="ONIONARCH_Tests_PersistenceTests_PostgreSqlDatabaseProviderTests_AddPostgreSql_Should_Throw_WhenTheRegistryIsNull"></a> AddPostgreSql\_Should\_Throw\_WhenTheRegistryIsNull\(\)

Verifies that registration rejects a null registry.

```csharp
[Test]
public void AddPostgreSql_Should_Throw_WhenTheRegistryIsNull()
```

### <a id="ONIONARCH_Tests_PersistenceTests_PostgreSqlDatabaseProviderTests_ConfigureEfCore_Should_UsePostgreSql_WithTheConnectionString"></a> ConfigureEfCore\_Should\_UsePostgreSql\_WithTheConnectionString\(\)

Verifies that the EF Core path is configured for PostgreSQL with the given connection string.

```csharp
[Test]
public void ConfigureEfCore_Should_UsePostgreSql_WithTheConnectionString()
```

### <a id="ONIONARCH_Tests_PersistenceTests_PostgreSqlDatabaseProviderTests_CreateConnection_Should_ReturnAnUnopenedNpgsqlConnection"></a> CreateConnection\_Should\_ReturnAnUnopenedNpgsqlConnection\(\)

Verifies that the Dapper path gets an unopened NpgsqlConnection for the connection string.

```csharp
[Test]
public void CreateConnection_Should_ReturnAnUnopenedNpgsqlConnection()
```

### <a id="ONIONARCH_Tests_PersistenceTests_PostgreSqlDatabaseProviderTests_SupportsBulkOperations_Should_BeTrue"></a> SupportsBulkOperations\_Should\_BeTrue\(\)

Verifies that entity-list bulk operations are reported as supported (an adapter is referenced).

```csharp
[Test]
public void SupportsBulkOperations_Should_BeTrue()
```

