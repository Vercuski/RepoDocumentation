# <a id="ONIONARCH_Tests_ApplicationTests_LoggingBehaviorTests"></a> Class LoggingBehaviorTests

Namespace: [ONIONARCH.Tests.ApplicationTests](ONIONARCH.Tests.ApplicationTests.md)  
Assembly: ONIONARCH.Tests.dll  

Unit tests for [LoggingBehavior<TRequest, TResponse\>](ONIONARCH.Application.Behaviors.LoggingBehavior-2.md), the pipeline behavior that logs
the start, completion, and failure of every request.

```csharp
[TestFixture]
public class LoggingBehaviorTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LoggingBehaviorTests](ONIONARCH.Tests.ApplicationTests.LoggingBehaviorTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_ApplicationTests_LoggingBehaviorTests_Handle_Should_LogEntryAndCompletion_AndReturnTheResponse"></a> Handle\_Should\_LogEntryAndCompletion\_AndReturnTheResponse\(\)

Verifies that a successful request is logged on entry and on completion, and that the inner
pipeline's response is returned unchanged.

```csharp
[Test]
public Task Handle_Should_LogEntryAndCompletion_AndReturnTheResponse()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

### <a id="ONIONARCH_Tests_ApplicationTests_LoggingBehaviorTests_Handle_Should_LogErrorAndRethrow_WhenTheInnerPipelineThrows"></a> Handle\_Should\_LogErrorAndRethrow\_WhenTheInnerPipelineThrows\(\)

Verifies that a failing request is logged at error level with the exception, and that the
exception is rethrown unchanged so the global exception handler still sees it.

```csharp
[Test]
public Task Handle_Should_LogErrorAndRethrow_WhenTheInnerPipelineThrows()
```

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task representing the asynchronous test.

