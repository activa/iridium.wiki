In general, all database operations are performed on a `Context` object. A Context object needs a DataProvider which is specific to the type of database you're using.

```csharp
var dbContext = new Vx.Context(new SqliteDataProvider("my.db"));

// store dbContext somewhere

// OR use the static Vx.DB property, which points to the first created context
```

All database providers also have a dedicated Context class that you can use:
```csharp
var dbContext = new SqliteContext("my.db");
```

Any database operation performed on a table needs a IDataSet<T>, which is an immutable object. To get a dataset for a context, call the `DataSet<T>()` method:

(note that the static Vx.DB property is used in this example)
```csharp
var customer = Vx.DB.DataSet<Customer>().Read(1);

// To work with single objects, you don't actually need a DataSet<T>:

var customer = Vx.DB.Read<Customer>(1);
//
Vx.DB.Insert(customer);
//
Vx.DB.Delete(customer);
```
The dataset class is lightweight so there's very little penalty in calling DataSet<T> every time, but it's not very readable so it may be better to store the dataset objects for later use:

```csharp
var dbCustomers = dbContext.DataSet<Customer>();
var dbOrders = dbContext.DataSet<Order>();
var dbProducts = dbContext.DataSet<Product>();

// You can use those datasets many times as they are immutable:

dbCustomers.Insert(new Customer { ... });
var someCustomers = dbCustomers.Where(...);
```

But there's a better way:

#####Deriving from Vx.Context

You can derive your own context class from Vx.Context and let Velox.DB create all the datasets for you:

```csharp
public class MyContext : SqliteContext
{
   public MyContext() : base("my.db") {}

   IDataSet<Customer> Customers; // will be assigned automatically
   IDataSet<Order> Orders;       // will be assigned automatically
   IDataSet<Product> Products;   // will be assigned automatically
}

// ....

var db = new MyContext();

var customer = db.Customers.Read(1);
```

######Static context

If you prefer to have your context and datasets available as static fields, you can do something like this:

```csharp
public static class DB
{
   public class MyContext : SqliteContext
   {
      public MyContext() : base("my.db") {}

      IDataSet<Customer> Customers;
      IDataSet<Order> Orders;
      IDataSet<Product> Products;
   }

   public static MyContext Context = new MyContext();
}

/// ...

public void Main()
{
    Console.WriteLine("We have {0} customers in the database",
                 DB.Context.Customers.Count()
              );
}
```
