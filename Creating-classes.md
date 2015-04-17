Classes for storing data can be defined as simple POCO classes, without any attributes or base classes.

For example:

```csharp
public class Product
{
   public int ProductID;
   public string ProductName;
   public decimal Price;
}
```

The default naming convention will map this class to a table "Product" with a primary key "ProductID". The default naming convention is to use `<Table>ID` as primary key and the name of the primary key of the related table for relations. The naming convention is fully configurable though. See [[Naming conventions]] for more information.

You can use the following attributes to customize the mapping of a class to a record:

* [Table.Name]
* [Column.PrimaryKey]
* [Column.PrimaryKey(AutoIncrement=true|false)]
* [Column.Name(columnName)]
* [Column.Size(size)]
* [Column.Size(size, scale)]
* [Column.LargeText]
* [Column.Indexed]

The class itself can be mapped to a different table by using the [Table.Name(tableName)] attribute

For example:

```csharp
[Table.Name("Products")]
public class Product
{
    [Column.PrimaryKey(AutoIncrement=true)]
    public int ProductID;

    [Column.Size(100) , Column.NotNull]
    public string ProductName;

    [Column.LargeText]
    public string ExtendedDescription;

    public decimal Price;    
}
```

#### Defining relations

You can define One-To-Many, Many-To-One relations in your classes by simply referencing the other object or collection:

```csharp
public class Order
{
    public int OrderID;

    // One-To-Many relation, using "OrderID" as key
    public IEnumerable<OrderItem> OrderItems;
}

public class OrderItem
{
    public int OrderItemID;
    public int OrderID;

    // Many-To-One relation, using "OrderID" as key
    public Order Order;
}
```

One-To-Many relations can be defined as any type that implements IEnumerable<T>, but you can make life a lot easier by declaring them as DataSet<T>. When you do, there's no need to explicitly load the relation because it will be lazy-loaded when you try to enumerate the collection.

```csharp
public class Order
{
    public int OrderID;

    // One-To-Many relation, using "OrderID" as key
    public DataSet<OrderItem> OrderItems;
}

// ...

int orderId = 1234;
var order = db.Read<Order>(orderId);

foreach (var item in order.OrderItems.Where(oi => oi.Price > 100.0))
{
    Console.WriteLine("Order Item {0}", item.OrderItemID);
}

// Note that this last statement will execute SQL similar to this:
// select * from OrderItem where OrderID=1234 and Price>100.0
```