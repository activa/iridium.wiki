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

    public decimal Price;    
}
```