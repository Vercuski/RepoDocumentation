# <a id="ONIONARCH_Tests_InfrastructureTests"></a> Namespace ONIONARCH.Tests.InfrastructureTests

### Classes

 [ApplicationVersionIntegrationTests](ONIONARCH.Tests.InfrastructureTests.ApplicationVersionIntegrationTests.md)

Boots the real ONIONARCH.Presentation.API host in-memory and verifies the application version is
surfaced where callers can see it: the <code>/health</code> response and the OpenAPI document.
Neither endpoint touches the database.

 [ApplicationVersionTests](ONIONARCH.Tests.InfrastructureTests.ApplicationVersionTests.md)

Unit tests for [ApplicationVersion](ONIONARCH.Infrastructure.Versioning.ApplicationVersion.md).

 [CorrelationIdIntegrationTests](ONIONARCH.Tests.InfrastructureTests.CorrelationIdIntegrationTests.md)

Boots the real ONIONARCH.Presentation.API host in-memory (via WebApplicationFactory) and
exercises it through an actual HttpClient, so this verifies the real Program.cs wiring —
including middleware order — rather than just the CorrelationIdMiddleware class in isolation.
Uses the /health endpoint, which answers (503, with its body) when no database is reachable, so
this test has no dependency on a real SQL Server/PostgreSQL/MySQL instance.

 [CorrelationIdMiddlewareTests](ONIONARCH.Tests.InfrastructureTests.CorrelationIdMiddlewareTests.md)

Unit tests for [CorrelationIdMiddleware](ONIONARCH.Infrastructure.Correlation.CorrelationIdMiddleware.md) in isolation, using a
[DefaultHttpContext](https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.http.defaulthttpcontext) and a stub next delegate.

 [GlobalExceptionHandlerTests](ONIONARCH.Tests.InfrastructureTests.GlobalExceptionHandlerTests.md)

Unit tests for [GlobalExceptionHandler](ONIONARCH.Infrastructure.Exceptions.GlobalExceptionHandler.md).

