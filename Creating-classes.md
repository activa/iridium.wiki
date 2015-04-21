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


|Attribute| On |Description|
|---------|----|-----------|
|[Table.Name]|Class|Specifies the name of the table for a class|
|[Column.PrimaryKey(AutoIncrement=true/false)]|Field|Defines a primary key field, optionally autoincremented|
|[Column.Name(columnName)]|Field|Specifies the name of the column a field should be mapped to|
|[Column.Size(size,scale)]|Field|The size (width) of a field in the database. Mostly used with string and decimal data types. The `scale` parameter is optional|
|[Column.LargeText]|Field|Marks the field as a large text field (blob text)|
|[Column.Indexed(indexName,Position=pos)]|Field|Creates an index for this field, optionally specifying the name of the index and the position of the field within that index|
|[Column.Null]|Field|Specifies that a field should be nullable in the database|
|[Column.NotNull]|Field|Specifies that a field should not be nullable in the database|
|[Column.Ignore]|Field|Does not map the field to a database field|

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