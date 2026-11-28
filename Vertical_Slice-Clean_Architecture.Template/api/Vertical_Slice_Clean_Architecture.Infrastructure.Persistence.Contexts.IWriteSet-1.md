# <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_IWriteSet_1"></a> Interface IWriteSet<TEntity\>

Namespace: [Vertical\_Slice\_Clean\_Architecture.Infrastructure.Persistence.Contexts](Vertical\_Slice\_Clean\_Architecture.Infrastructure.Persistence.Contexts.md)  
Assembly: Vertical\-Slice\_Clean\-Architecture.Infrastructure.dll  

Stages changes to one entity type on [ICommandDbContext](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md). It cannot read: there is
no query, enumeration or lookup by key. Changes are written by [ICommandDbContext.SaveChangesAsync](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md#Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_SaveChangesAsync_System_Threading_CancellationToken_).

```csharp
public interface IWriteSet<in TEntity> where TEntity : class
```

#### Type Parameters

`TEntity` 

The entity type.

## Methods

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_IWriteSet_1_Add__0_"></a> Add\(TEntity\)

Marks <code class="paramref">entity</code> to be inserted.

```csharp
void Add(TEntity entity)
```

#### Parameters

`entity` TEntity

The new entity.

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_IWriteSet_1_AddRange_System_Collections_Generic_IEnumerable__0__"></a> AddRange\(IEnumerable<TEntity\>\)

Marks every entity in <code class="paramref">entities</code> to be inserted.

```csharp
void AddRange(IEnumerable<in TEntity> entities)
```

#### Parameters

`entities` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<TEntity\>

The new entities.

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_IWriteSet_1_Attach__0_"></a> Attach\(TEntity\)

Starts tracking an existing <code class="paramref">entity</code> as unchanged, so only the properties
changed afterwards are written.

```csharp
void Attach(TEntity entity)
```

#### Parameters

`entity` TEntity

An entity that already exists in the database, with its key set.

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_IWriteSet_1_Remove__0_"></a> Remove\(TEntity\)

Marks an existing <code class="paramref">entity</code> to be deleted.

```csharp
void Remove(TEntity entity)
```

#### Parameters

`entity` TEntity

An entity that already exists in the database, with its key set.

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_IWriteSet_1_RemoveRange_System_Collections_Generic_IEnumerable__0__"></a> RemoveRange\(IEnumerable<TEntity\>\)

Marks every entity in <code class="paramref">entities</code> to be deleted.

```csharp
void RemoveRange(IEnumerable<in TEntity> entities)
```

#### Parameters

`entities` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<TEntity\>

Entities that already exist in the database, with their keys set.

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_IWriteSet_1_Update__0_"></a> Update\(TEntity\)

Marks an existing <code class="paramref">entity</code> to be updated; every property is written.

```csharp
void Update(TEntity entity)
```

#### Parameters

`entity` TEntity

An entity that already exists in the database, with its key set.

