# <a id="ONIONARCH_Tests_ApplicationTests"></a> Namespace ONIONARCH.Tests.ApplicationTests

### Classes

 [LoggingBehaviorTests](ONIONARCH.Tests.ApplicationTests.LoggingBehaviorTests.md)

Unit tests for [LoggingBehavior<TRequest, TResponse\>](ONIONARCH.Application.Behaviors.LoggingBehavior-2.md), the pipeline behavior that logs
the start, completion, and failure of every request.

 [LoggingBehaviorTests.PingRequest](ONIONARCH.Tests.ApplicationTests.LoggingBehaviorTests.PingRequest.md)

A minimal request type for driving the behavior directly.

 [SampleDtoTests](ONIONARCH.Tests.ApplicationTests.SampleDtoTests.md)

Unit tests for the sample slice's DTO mappings between API payloads and
[SampleEntityDefinition](ONIONARCH.Domain.Entities.SampleEntityDefinition.md).

 [SampleEntityDapperHandlerTests](ONIONARCH.Tests.ApplicationTests.SampleEntityDapperHandlerTests.md)

Unit tests for the Dapper sample handlers, dispatched through the real [ISender](ONIONARCH.Application.Abstractions.ISender.md) and
pipeline with the repository ports faked.

 [SampleEntityEFCoreHandlerTests](ONIONARCH.Tests.ApplicationTests.SampleEntityEFCoreHandlerTests.md)

Unit tests for the single-entity EF Core sample handlers, dispatched through the real
[ISender](ONIONARCH.Application.Abstractions.ISender.md) and pipeline with the context ports faked. (The bulk handlers run against a
real database in <code>BulkCommandDbContextTests</code>.)

