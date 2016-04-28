Transactions can be implemented by creating a Vx.Transaction object and calling Commmit() or Rollback() on the object:

```csharp
using (var transaction = new Vx.Transaction(dbContext))
{
   dbContext.Insert(new Product() {...});

   dbContext.Commit();
}
```
```csharp
using (var transaction = new Vx.Transaction(dbContext))
{
   dbContext.Insert(new Product() {...});

   dbContext.Rollback();
}
```
If Commit() isn't called before the transaction object is disposed, an implicit rollback is performed.
