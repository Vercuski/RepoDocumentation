# <a id="ONIONARCH_Tests_PersistenceTests_DbConnectionFactoryTests"></a> Class DbConnectionFactoryTests

Namespace: [ONIONARCH.Tests.PersistenceTests](ONIONARCH.Tests.PersistenceTests.md)  
Assembly: ONIONARCH.Tests.dll  

Unit tests for the Dapper connection factories, which pair each CQRS side's connection string with
that side's database provider.

```csharp
[TestFixture]
public class DbConnectionFactoryTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DbConnectionFactoryTests](ONIONARCH.Tests.PersistenceTests.DbConnectionFactoryTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_PersistenceTests_DbConnectionFactoryTests_ConnectionFactories_Should_CreateANewConnection_OnEveryCall"></a> ConnectionFactories\_Should\_CreateANewConnection\_OnEveryCall\(\)

Verifies that every call creates a new connection (Dapper callers dispose them), rather than
handing out a shared one.

```csharp
[Test]
public void ConnectionFactories_Should_CreateANewConnection_OnEveryCall()
```

### <a id="ONIONARCH_Tests_PersistenceTests_DbConnectionFactoryTests_DbReadOnlyConnectionFactory_Should_CreateConnections_FromTheQueryConnectionString"></a> DbReadOnlyConnectionFactory\_Should\_CreateConnections\_FromTheQueryConnectionString\(\)

Verifies that the read-only factory opens connections with the query connection string.

```csharp
[Test]
public void DbReadOnlyConnectionFactory_Should_CreateConnections_FromTheQueryConnectionString()
```

### <a id="ONIONARCH_Tests_PersistenceTests_DbConnectionFactoryTests_DbWriteConnectionFactory_Should_CreateConnections_FromTheCommandConnectionString"></a> DbWriteConnectionFactory\_Should\_CreateConnections\_FromTheCommandConnectionString\(\)

Verifies that the write factory opens connections with the command connection string.

```csharp
[Test]
public void DbWriteConnectionFactory_Should_CreateConnections_FromTheCommandConnectionString()
```

