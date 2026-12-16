# <a id="ONIONARCH_Tests_PersistenceTests"></a> Namespace ONIONARCH.Tests.PersistenceTests

### Classes

 [BulkCommandDbContextTests](ONIONARCH.Tests.PersistenceTests.BulkCommandDbContextTests.md)

Tests for the EF Core bulk port ([IBulkCommandDbContext](ONIONARCH.Application.Abstractions.Context.IBulkCommandDbContext.md)) and the sample bulk commands,
wired exactly as a host wires them (<code>AddApplicationRegistration</code> + <code>AddPersistenceRegistrations</code>)
but against an in-memory SQLite database.

 [DatabaseHealthCheckTests](ONIONARCH.Tests.PersistenceTests.DatabaseHealthCheckTests.md)

Tests for the database health check that <code>AddPersistenceRegistrations</code> adds to <code>/health</code>,
run through the health check service as a host runs it, against SQLite databases: an in-memory one
that answers, and a read-only file that does not exist, which cannot be opened.

 [DatabaseProviderRegistryTests](ONIONARCH.Tests.PersistenceTests.DatabaseProviderRegistryTests.md)

Unit tests for [DatabaseProviderRegistry](ONIONARCH.Persistence.Providers.DatabaseProviderRegistry.md) and the provider registration extensions.

 [DbConnectionFactoryTests](ONIONARCH.Tests.PersistenceTests.DbConnectionFactoryTests.md)

Unit tests for the Dapper connection factories, which pair each CQRS side's connection string with
that side's database provider.

 [EfCoreDbContextTests](ONIONARCH.Tests.PersistenceTests.EfCoreDbContextTests.md)

Tests for [CommandDbContext](ONIONARCH.Persistence.Contexts.CommandDbContext.md) and [QueryDbContext](ONIONARCH.Persistence.Contexts.QueryDbContext.md) through their Application
ports ([ICommandDbContext](ONIONARCH.Application.Abstractions.Context.ICommandDbContext.md), [IUnitOfWork](ONIONARCH.Application.Abstractions.IUnitOfWork.md), [IQueryDbContext](ONIONARCH.Application.Abstractions.Context.IQueryDbContext.md)),
against an in-memory SQLite database.

 [MySqlDatabaseProviderTests](ONIONARCH.Tests.PersistenceTests.MySqlDatabaseProviderTests.md)

Unit tests for the MySQL provider's registration and configuration. The provider type is internal,
so every test reaches it the way a host does: through <code>AddMySql</code> and the registry.

 [PersistenceRegistrationTests](ONIONARCH.Tests.PersistenceTests.PersistenceRegistrationTests.md)

Tests for the startup validation in <code>AddPersistenceRegistrations</code>: a misconfigured database
platform must fail the host at startup with a message that says which CQRS side is wrong.

 [PostgreSqlDatabaseProviderTests](ONIONARCH.Tests.PersistenceTests.PostgreSqlDatabaseProviderTests.md)

Unit tests for the PostgreSQL provider. The provider type is internal, so every test reaches it the
way a host does: through <code>AddPostgreSql</code> and the registry.

 [SampleEntityDapperRepositoryTests](ONIONARCH.Tests.PersistenceTests.SampleEntityDapperRepositoryTests.md)

Tests for the Dapper sample repositories, running their real SQL against an in-memory SQLite
<code>SampleTable</code> through the real connection factories.

 [SqlServerDatabaseProviderTests](ONIONARCH.Tests.PersistenceTests.SqlServerDatabaseProviderTests.md)

Unit tests for the SQL Server provider. The provider type is internal, so every test reaches it the
way a host does: through <code>AddSqlServer</code> and the registry.

