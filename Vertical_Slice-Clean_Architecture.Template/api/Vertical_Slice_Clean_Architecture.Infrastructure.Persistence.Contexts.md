# <a id="Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts"></a> Namespace Vertical\_Slice\_Clean\_Architecture.Infrastructure.Persistence.Contexts

### Interfaces

 [ICommandDbContext](Vertical\_Slice\_Clean\_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md)

The write side of the database, connected through <code>ConnectionStrings:CommandDbConnection</code>.
Slices that change data depend on this interface.

 [IQueryDbContext](Vertical\_Slice\_Clean\_Architecture.Infrastructure.Persistence.Contexts.IQueryDbContext.md)

The read side of the database, connected through <code>ConnectionStrings:QueryDbConnection</code>.
Slices that read data depend on this interface.

 [IWriteSet<TEntity\>](Vertical\_Slice\_Clean\_Architecture.Infrastructure.Persistence.Contexts.IWriteSet\-1.md)

Stages changes to one entity type on [ICommandDbContext](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md). It cannot read: there is
no query, enumeration or lookup by key. Changes are written by [ICommandDbContext.SaveChangesAsync](Vertical_Slice_Clean_Architecture.Infrastructure.Persistence.Contexts.ICommandDbContext.md#Vertical_Slice_Clean_Architecture_Infrastructure_Persistence_Contexts_ICommandDbContext_SaveChangesAsync_System_Threading_CancellationToken_).

