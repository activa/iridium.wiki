To use Velox.DB with SQLite in a regular Windows application, add the Velox.DB.Sqlite Nuget package to your app. All required libraries will be installed, including the 32 bit and 64 bit native Sqlite DLLs.

#### Using a SQLite database

##### The simplest way

```csharp
SqliteContext.Use("Data\\my.db");

// ...

Vx.DB.CreateTable<Customer>();
//
Vx.DB.DataSet<Customer>().Save(new Customer { Name = "John" });
//
var johnCustomers = from c in Vx.DB.DataSet<Customer>() 
                    where c.Name.StartsWith("John") 
                    select c;
```

##### The better way
```csharp
public class DbContext : SqliteContext
{
     public DbContext() : base("Data\\my.db")
     {
     }

     public IDataSet<Customer> Customers {get;set;}
     public IDataSet<Product> Products {get;set;}
}

// ...

var dbContext = new DbContext();
//
dbContext.Customers.Save(new Customer { Name = "John" });
//
var johnCustomers = from c in Vx.DB.DataSet<Customer>() 
                    where c.Name.StartsWith("John") 
                    select c;
```

You can also set the name of the database file later if you prefer (as long as you set it before the first data access):

```csharp
public class DbContext : SqliteContext
{
     public IDataSet<Customer> Customers {get;set;}
     public IDataSet<Product> Products {get;set;}
}

// ...

var dbContext = new DbContext();

// ...

dbContext.FileName = "Data\\my.db";

// ...

dbContext.Customers.Save(new Customer { Name = "John" });
```
