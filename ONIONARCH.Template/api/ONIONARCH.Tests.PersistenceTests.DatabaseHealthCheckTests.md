# <a id="ONIONARCH_Tests_PersistenceTests_DatabaseHealthCheckTests"></a> Class DatabaseHealthCheckTests

Namespace: [ONIONARCH.Tests.PersistenceTests](ONIONARCH.Tests.PersistenceTests.md)  
Assembly: ONIONARCH.Tests.dll  

Tests for the database health check that <code>AddPersistenceRegistrations</code> adds to <code>/health</code>,
run through the health check service as a host runs it, against SQLite databases: an in-memory one
that answers, and a read-only file that does not exist, which cannot be opened.

```csharp
[TestFixture]
public class DatabaseHealthCheckTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DatabaseHealthCheckTests](ONIONARCH.Tests.PersistenceTests.DatabaseHealthCheckTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_PersistenceTests_DatabaseHealthCheckTests_Check_Should_BeHealthy_WhenBothDatabasesAnswer"></a> Check\_Should\_BeHealthy\_WhenBothDatabasesAnswer\(\)

Verifies that the check is healthy when both databases answer, and names their state.

```csharp
[Test]
public Task Check_Should_BeHealthy_WhenBothDatabasesAnswer()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_DatabaseHealthCheckTests_Check_Should_BeUnhealthy_NamingTheSide_WhenADatabaseDoesNotAnswer_System_Boolean_System_Boolean_System_String_"></a> Check\_Should\_BeUnhealthy\_NamingTheSide\_WhenADatabaseDoesNotAnswer\(bool, bool, string\)

Verifies that the check is unhealthy when either database, or both, cannot be reached, and says which.

```csharp
[TestCase(true, false, "The command database is not reachable.")]
[TestCase(false, true, "The query database is not reachable.")]
[TestCase(false, false, "Neither database is reachable.")]
public Task Check_Should_BeUnhealthy_NamingTheSide_WhenADatabaseDoesNotAnswer(bool queryReachable, bool commandReachable, string description)
```

#### Parameters

`queryReachable` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Whether the query database answers.

`commandReachable` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Whether the command database answers.

`description` [string](https://learn.microsoft.com/dotnet/api/system.string)

The description expected.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

### <a id="ONIONARCH_Tests_PersistenceTests_DatabaseHealthCheckTests_Check_Should_BeUnhealthy_WhenAConnectionStringIsRejected"></a> Check\_Should\_BeUnhealthy\_WhenAConnectionStringIsRejected\(\)

Verifies that a connection string the driver rejects is reported as an unreachable database, so
<code>/health</code> answers 503 rather than failing the request.

```csharp
[Test]
public Task Check_Should_BeUnhealthy_WhenAConnectionStringIsRejected()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_DatabaseHealthCheckTests_Check_Should_NameEachSidesPlatform"></a> Check\_Should\_NameEachSidesPlatform\(\)

Verifies that the data names each side's platform, which may differ.

```csharp
[Test]
public Task Check_Should_NameEachSidesPlatform()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PersistenceTests_DatabaseHealthCheckTests_Registration_Should_HaveATimeout"></a> Registration\_Should\_HaveATimeout\(\)

Verifies that the check is registered once, with a timeout, so an unreachable database cannot make
<code>/health</code> hang until the driver's own connect timeout.

```csharp
[Test]
public void Registration_Should_HaveATimeout()
```

