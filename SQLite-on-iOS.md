To use Velox.DB with SQLite in Xamarin.iOS, add the Velox.DB.Sqlite Nuget package to your app. All required libraries will be installed.

#### Using a SQLite database

##### The simplest way

```csharp
var dbName = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.Personal), "my.db";

SqliteContext.Use(dbName);

// ...

Vx.DB.CreateTable<Customer>();
Vx.DB.DataSet<Customer>().Save(new Customer { Name = "John" });
```

##### The better way
```csharp
public class DbContext : SqliteContext
{
     public DbContext() : base(Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.Personal), "my.db")
     {
     }

     public IDataSet<Customer> Customers {get;set;}
     public IDataSet<Product> Products {get;set;}
}

// ...

var dbContext = new DbContext();

dbContext.Customers.Save(new Customer { Name = "John" });
```
