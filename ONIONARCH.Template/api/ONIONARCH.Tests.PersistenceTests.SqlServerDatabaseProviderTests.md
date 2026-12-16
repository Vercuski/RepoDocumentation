# <a id="ONIONARCH_Tests_PersistenceTests_SqlServerDatabaseProviderTests"></a> Class SqlServerDatabaseProviderTests

Namespace: [ONIONARCH.Tests.PersistenceTests](ONIONARCH.Tests.PersistenceTests.md)  
Assembly: ONIONARCH.Tests.dll  

Unit tests for the SQL Server provider. The provider type is internal, so every test reaches it the
way a host does: through <code>AddSqlServer</code> and the registry.

```csharp
[TestFixture]
public class SqlServerDatabaseProviderTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SqlServerDatabaseProviderTests](ONIONARCH.Tests.PersistenceTests.SqlServerDatabaseProviderTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_PersistenceTests_SqlServerDatabaseProviderTests_AddSqlServer_Should_RegisterTheProvider_UnderItsPlatformKey"></a> AddSqlServer\_Should\_RegisterTheProvider\_UnderItsPlatformKey\(\)

Verifies that registration adds the provider under the documented configuration key.

```csharp
[Test]
public void AddSqlServer_Should_RegisterTheProvider_UnderItsPlatformKey()
```

### <a id="ONIONARCH_Tests_PersistenceTests_SqlServerDatabaseProviderTests_AddSqlServer_Should_Throw_WhenTheRegistryIsNull"></a> AddSqlServer\_Should\_Throw\_WhenTheRegistryIsNull\(\)

Verifies that registration rejects a null registry.

```csharp
[Test]
public void AddSqlServer_Should_Throw_WhenTheRegistryIsNull()
```

### <a id="ONIONARCH_Tests_PersistenceTests_SqlServerDatabaseProviderTests_ConfigureEfCore_Should_UseSqlServer_WithTheConnectionString"></a> ConfigureEfCore\_Should\_UseSqlServer\_WithTheConnectionString\(\)

Verifies that the EF Core path is configured for SQL Server with the given connection string.

```csharp
[Test]
public void ConfigureEfCore_Should_UseSqlServer_WithTheConnectionString()
```

### <a id="ONIONARCH_Tests_PersistenceTests_SqlServerDatabaseProviderTests_CreateConnection_Should_ReturnAnUnopenedSqlConnection"></a> CreateConnection\_Should\_ReturnAnUnopenedSqlConnection\(\)

Verifies that the Dapper path gets an unopened SqlConnection for the connection string.

```csharp
[Test]
public void CreateConnection_Should_ReturnAnUnopenedSqlConnection()
```

### <a id="ONIONARCH_Tests_PersistenceTests_SqlServerDatabaseProviderTests_SupportsBulkOperations_Should_BeTrue"></a> SupportsBulkOperations\_Should\_BeTrue\(\)

Verifies that entity-list bulk operations are reported as supported (an adapter is referenced).

```csharp
[Test]
public void SupportsBulkOperations_Should_BeTrue()
```

