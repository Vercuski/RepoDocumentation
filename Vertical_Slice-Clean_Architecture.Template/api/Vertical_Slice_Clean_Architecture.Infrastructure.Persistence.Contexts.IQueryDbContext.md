# <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_IQueryDbContext"></a> Interface IQueryDbContext

Namespace: [Vertical\_Slice\_Clean\_Architecture.Infrastructure.Persistence.Contexts](Vertical\_Slice\_Clean\_Architecture.Infrastructure.Persistence.Contexts.md)  
Assembly: Vertical\-Slice\_Clean\-Architecture.Infrastructure.dll  

The read side of the database, connected through <code>ConnectionStrings:QueryDbConnection</code>.
Slices that read data depend on this interface.

```csharp
public interface IQueryDbContext
```

## Remarks

It can only query: [IQueryDbContext.Set<TEntity\>](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.IQueryDbContext.md#Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_IQueryDbContext_Set__1) returns an [IQueryable](https://learn.microsoft.com/dotnet/api/system.linq.iqueryable-1) for any entity
in the model, so there is no way to add, update or remove entities or to save changes through it.
Entities read here are not tracked. Use [ICommandDbContext](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md) to change data.

## Methods

### <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_IQueryDbContext_Set__1"></a> Set<TEntity\>\(\)

Gets a no-tracking query over the rows of <code class="typeparamref">TEntity</code>.

```csharp
IQueryable<TEntity> Set<TEntity>() where TEntity : class
```

#### Returns

 [IQueryable](https://learn.microsoft.com/dotnet/api/system.linq.iqueryable\-1)<TEntity\>

The query.

#### Type Parameters

`TEntity` 

An entity in the model, that is, one with an <code>IEntityTypeConfiguration</code> in
<code>Persistence/Configurations</code>. Any other type throws [InvalidOperationException](https://learn.microsoft.com/dotnet/api/system.invalidoperationexception).

