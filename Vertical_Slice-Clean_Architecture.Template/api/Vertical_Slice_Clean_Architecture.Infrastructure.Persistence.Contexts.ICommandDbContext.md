# <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext"></a> Interface ICommandDbContext

Namespace: [Vertical\_Slice\_Clean\_Architecture.Infrastructure.Persistence.Contexts](Vertical\_Slice\_Clean\_Architecture.Infrastructure.Persistence.Contexts.md)  
Assembly: Vertical\-Slice\_Clean\-Architecture.Infrastructure.dll  

The write side of the database, connected through <code>ConnectionStrings:CommandDbConnection</code>.
Slices that change data depend on this interface.

```csharp
public interface ICommandDbContext
```

## Remarks

<p>
It can do everything except query: [ICommandDbContext.Set<TEntity\>](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md#Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_Set__1) returns an [IWriteSet<TEntity\>](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.IWriteSet-1.md)
for any entity in the model, which adds, attaches, updates and removes entities but cannot read them,
and changes are committed with [ICommandDbContext.SaveChangesAsync](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md#Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_SaveChangesAsync_System_Threading_CancellationToken_), optionally inside a transaction from
[ICommandDbContext.BeginTransactionAsync](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md#Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_BeginTransactionAsync_System_Threading_CancellationToken_). Changes to several entity types are saved together.
</p>
<p>
Reads a command needs, such as checking that a value is not already in use, go through
[IQueryDbContext](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.IQueryDbContext.md). When the query side is a replica that read can lag behind the
command side, so enforce rules that must hold (uniqueness, for example) with database constraints too.
</p>
<p>
For large batches, the bulk methods ([ICommandDbContext.BulkInsertAsync<TEntity\>](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md#Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_BulkInsertAsync__1_System_Collections_Generic_IEnumerable___0__EFCore_BulkExtensions_BulkConfig_System_Threading_CancellationToken_), [ICommandDbContext.BulkUpdateAsync<TEntity\>](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md#Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_BulkUpdateAsync__1_System_Collections_Generic_IEnumerable___0__EFCore_BulkExtensions_BulkConfig_System_Threading_CancellationToken_),
[ICommandDbContext.BulkDeleteAsync<TEntity\>](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md#Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_BulkDeleteAsync__1_System_Collections_Generic_IEnumerable___0__EFCore_BulkExtensions_BulkConfig_System_Threading_CancellationToken_) and the rest, from EFCore.BulkExtensions) write straight to the database in
one round trip per batch. They bypass the change tracker: they do not see changes staged through
[ICommandDbContext.Set<TEntity\>](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md#Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_Set__1), and they do not wait for [ICommandDbContext.SaveChangesAsync](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md#Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_SaveChangesAsync_System_Threading_CancellationToken_). Each call commits on
its own unless it runs inside a transaction from [ICommandDbContext.BeginTransactionAsync](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md#Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_BeginTransactionAsync_System_Threading_CancellationToken_).
</p>

## Methods

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_BeginTransactionAsync_System_Threading_CancellationToken_"></a> BeginTransactionAsync\(CancellationToken\)

Starts a transaction on the command database, for work that spans several saves.
A single [ICommandDbContext.SaveChangesAsync](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md#Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_SaveChangesAsync_System_Threading_CancellationToken_) is already transactional.

```csharp
Task<IDbContextTransaction> BeginTransactionAsync(CancellationToken cancellationToken = default)
```

#### Parameters

`cancellationToken` [CancellationToken](https://learn.microsoft.com/dotnet/api/system.threading.cancellationtoken)

A token that cancels starting the transaction.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task\-1)<[IDbContextTransaction](https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.storage.idbcontexttransaction)\>

The transaction; commit it, or dispose it to roll back.

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_BulkDeleteAsync__1_System_Collections_Generic_IEnumerable___0__EFCore_BulkExtensions_BulkConfig_System_Threading_CancellationToken_"></a> BulkDeleteAsync<TEntity\>\(IEnumerable<TEntity\>, BulkConfig?, CancellationToken\)

```csharp
Task BulkDeleteAsync<TEntity>(IEnumerable<TEntity> entities, BulkConfig? bulkConfig = null, CancellationToken cancellationToken = default) where TEntity : class
```

#### Parameters

`entities` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<TEntity\>

Entities that exist in the database, with their keys set.

`bulkConfig` [BulkConfig](https://github.com/borisdj/EFCore.BulkExtensions/blob/main/EFCore.BulkExtensions.Core/BulkConfig.cs)?

Optional settings, such as `UpdateByProperties` to match on other columns.

`cancellationToken` [CancellationToken](https://learn.microsoft.com/dotnet/api/system.threading.cancellationtoken)

A token that cancels the operation.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task that completes when the rows are deleted.

#### Type Parameters

`TEntity` 

An entity in the model.

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_BulkInsertAsync__1_System_Collections_Generic_IEnumerable___0__EFCore_BulkExtensions_BulkConfig_System_Threading_CancellationToken_"></a> BulkInsertAsync<TEntity\>\(IEnumerable<TEntity\>, BulkConfig?, CancellationToken\)

Inserts every entity in <code class="paramref">entities</code> in one bulk operation.

```csharp
Task BulkInsertAsync<TEntity>(IEnumerable<TEntity> entities, BulkConfig? bulkConfig = null, CancellationToken cancellationToken = default) where TEntity : class
```

#### Parameters

`entities` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<TEntity\>

The new entities.

`bulkConfig` [BulkConfig](https://github.com/borisdj/EFCore.BulkExtensions/blob/main/EFCore.BulkExtensions.Core/BulkConfig.cs)?

Optional settings, such as `BatchSize` or `SetOutputIdentity`
to copy database-generated keys back onto <code class="paramref">entities</code>.

`cancellationToken` [CancellationToken](https://learn.microsoft.com/dotnet/api/system.threading.cancellationtoken)

A token that cancels the operation.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task that completes when the rows are written.

#### Type Parameters

`TEntity` 

An entity in the model.

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_BulkInsertOrUpdateAsync__1_System_Collections_Generic_IEnumerable___0__EFCore_BulkExtensions_BulkConfig_System_Threading_CancellationToken_"></a> BulkInsertOrUpdateAsync<TEntity\>\(IEnumerable<TEntity\>, BulkConfig?, CancellationToken\)

Inserts the entities in <code class="paramref">entities</code> that do not exist yet and updates the ones that
do (an upsert), in one bulk operation, matching rows by primary key.

```csharp
Task BulkInsertOrUpdateAsync<TEntity>(IEnumerable<TEntity> entities, BulkConfig? bulkConfig = null, CancellationToken cancellationToken = default) where TEntity : class
```

#### Parameters

`entities` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<TEntity\>

The entities to insert or update.

`bulkConfig` [BulkConfig](https://github.com/borisdj/EFCore.BulkExtensions/blob/main/EFCore.BulkExtensions.Core/BulkConfig.cs)?

Optional settings, such as `UpdateByProperties` to match on other columns.

`cancellationToken` [CancellationToken](https://learn.microsoft.com/dotnet/api/system.threading.cancellationtoken)

A token that cancels the operation.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task that completes when the rows are written.

#### Type Parameters

`TEntity` 

An entity in the model.

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_BulkInsertOrUpdateOrDeleteAsync__1_System_Collections_Generic_IEnumerable___0__EFCore_BulkExtensions_BulkConfig_System_Threading_CancellationToken_"></a> BulkInsertOrUpdateOrDeleteAsync<TEntity\>\(IEnumerable<TEntity\>, BulkConfig?, CancellationToken\)

Makes the <code class="typeparamref">TEntity</code> table match <code class="paramref">entities</code> in one bulk operation:
inserts the new ones, updates the existing ones, and <b>deletes every other row in the table</b>.

```csharp
Task BulkInsertOrUpdateOrDeleteAsync<TEntity>(IEnumerable<TEntity> entities, BulkConfig? bulkConfig = null, CancellationToken cancellationToken = default) where TEntity : class
```

#### Parameters

`entities` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<TEntity\>

The complete set of rows the table should hold.

`bulkConfig` [BulkConfig](https://github.com/borisdj/EFCore.BulkExtensions/blob/main/EFCore.BulkExtensions.Core/BulkConfig.cs)?

Optional settings, such as `UpdateByProperties` to match on other columns.

`cancellationToken` [CancellationToken](https://learn.microsoft.com/dotnet/api/system.threading.cancellationtoken)

A token that cancels the operation.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task that completes when the rows are written.

#### Type Parameters

`TEntity` 

An entity in the model.

#### Remarks

Passing an empty sequence deletes every row. Use `BulkConfig`'s synchronize filter to limit
the delete to a subset of rows. Available on SQL Server only.

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_BulkSaveChangesAsync_EFCore_BulkExtensions_BulkConfig_System_Threading_CancellationToken_"></a> BulkSaveChangesAsync\(BulkConfig?, CancellationToken\)

Saves every pending change staged through [ICommandDbContext.Set<TEntity\>](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md#Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_Set__1) as bulk operations instead of
row-by-row statements. Use it in place of [ICommandDbContext.SaveChangesAsync](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md#Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_SaveChangesAsync_System_Threading_CancellationToken_) when thousands of changes are staged.

```csharp
Task BulkSaveChangesAsync(BulkConfig? bulkConfig = null, CancellationToken cancellationToken = default)
```

#### Parameters

`bulkConfig` [BulkConfig](https://github.com/borisdj/EFCore.BulkExtensions/blob/main/EFCore.BulkExtensions.Core/BulkConfig.cs)?

Optional settings, such as `BatchSize`.

`cancellationToken` [CancellationToken](https://learn.microsoft.com/dotnet/api/system.threading.cancellationtoken)

A token that cancels the save.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task that completes when the changes are written.

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_BulkUpdateAsync__1_System_Collections_Generic_IEnumerable___0__EFCore_BulkExtensions_BulkConfig_System_Threading_CancellationToken_"></a> BulkUpdateAsync<TEntity\>\(IEnumerable<TEntity\>, BulkConfig?, CancellationToken\)

Updates every entity in <code class="paramref">entities</code> in one bulk operation, matching rows by primary key.

```csharp
Task BulkUpdateAsync<TEntity>(IEnumerable<TEntity> entities, BulkConfig? bulkConfig = null, CancellationToken cancellationToken = default) where TEntity : class
```

#### Parameters

`entities` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<TEntity\>

Entities that already exist in the database, with their keys set.

`bulkConfig` [BulkConfig](https://github.com/borisdj/EFCore.BulkExtensions/blob/main/EFCore.BulkExtensions.Core/BulkConfig.cs)?

Optional settings, such as `UpdateByProperties` to match on other columns, or
`PropertiesToInclude` to write only some columns.

`cancellationToken` [CancellationToken](https://learn.microsoft.com/dotnet/api/system.threading.cancellationtoken)

A token that cancels the operation.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task that completes when the rows are written.

#### Type Parameters

`TEntity` 

An entity in the model.

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_SaveChangesAsync_System_Threading_CancellationToken_"></a> SaveChangesAsync\(CancellationToken\)

Saves every pending add, update and remove, across all entity types, to the command database.

```csharp
Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
```

#### Parameters

`cancellationToken` [CancellationToken](https://learn.microsoft.com/dotnet/api/system.threading.cancellationtoken)

A token that cancels the save.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task\-1)<[int](https://learn.microsoft.com/dotnet/api/system.int32)\>

The number of rows written.

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_Set__1"></a> Set<TEntity\>\(\)

Gets the write-only set of <code class="typeparamref">TEntity</code> rows.

```csharp
IWriteSet<TEntity> Set<TEntity>() where TEntity : class
```

#### Returns

 [IWriteSet](Vertical\_Slice\_Clean\_Architecture.Infrastructure.Persistence.Contexts.IWriteSet\-1.md)<TEntity\>

The write set.

#### Type Parameters

`TEntity` 

An entity in the model, that is, one with an <code>IEntityTypeConfiguration</code> in
<code>Persistence/Configurations</code>. Any other type throws [InvalidOperationException](https://learn.microsoft.com/dotnet/api/system.invalidoperationexception)
when the set is used.

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_TruncateAsync__1_System_Threading_CancellationToken_"></a> TruncateAsync<TEntity\>\(CancellationToken\)

Removes every row from the table <code class="typeparamref">TEntity</code> is mapped to, with <code>TRUNCATE TABLE</code>.

```csharp
Task TruncateAsync<TEntity>(CancellationToken cancellationToken = default) where TEntity : class
```

#### Parameters

`cancellationToken` [CancellationToken](https://learn.microsoft.com/dotnet/api/system.threading.cancellationtoken)

A token that cancels the operation.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

A task that completes when the table is empty.

#### Type Parameters

`TEntity` 

An entity in the model. Any other type throws [InvalidOperationException](https://learn.microsoft.com/dotnet/api/system.invalidoperationexception).

#### Remarks

<p>
Faster than deleting the rows, but database errors are not caught: truncating a table that another
table's foreign key references fails on SQL Server and PostgreSQL, and the caller sees that exception.
</p>
<p>
On MySQL, <code>TRUNCATE</code> commits implicitly, so it cannot be rolled back even inside a transaction
from [ICommandDbContext.BeginTransactionAsync](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md#Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_BeginTransactionAsync_System_Threading_CancellationToken_). On SQL Server and PostgreSQL it can.
</p>

