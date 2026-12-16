# <a id="ONIONARCH_Tests_PresentationTests_ConsoleHost_WorkerTests"></a> Class WorkerTests

Namespace: [ONIONARCH.Tests.PresentationTests.ConsoleHost](ONIONARCH.Tests.PresentationTests.ConsoleHost.md)  
Assembly: ONIONARCH.Tests.dll  

Tests for the console host's sample [Worker](ONIONARCH.Presentation.Console.Worker.md): each loop iteration is a unit of work with
its own correlation ID, logged inside a correlation ID scope, until the host stops it.

```csharp
[TestFixture]
public class WorkerTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[WorkerTests](ONIONARCH.Tests.PresentationTests.ConsoleHost.WorkerTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_PresentationTests_ConsoleHost_WorkerTests_Worker_Should_LogEachHeartbeat_InsideItsOwnCorrelationIdScope"></a> Worker\_Should\_LogEachHeartbeat\_InsideItsOwnCorrelationIdScope\(\)

Verifies that every heartbeat is logged inside a scope carrying a fresh correlation ID, and that
the worker stops cleanly when the host stops it.

```csharp
[Test]
public Task Worker_Should_LogEachHeartbeat_InsideItsOwnCorrelationIdScope()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_PresentationTests_ConsoleHost_WorkerTests_Worker_Should_NotLog_WhenInformationIsDisabled"></a> Worker\_Should\_NotLog\_WhenInformationIsDisabled\(\)

Verifies that nothing is written when information logging is disabled.

```csharp
[Test]
public Task Worker_Should_NotLog_WhenInformationIsDisabled()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

