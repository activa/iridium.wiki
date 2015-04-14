Classes are mapped to tables using naming conventions and/or attributes. Attributes have priority over naming conventions.

The default naming convention is:
- Primary key name: "<TableName>ID" *(for example: `ProductID`)*
- Integer primary keys are auto-increment by default
- Relation column: name of the primary key of the related table
- Fields ending in "ID" are indexed.

The default naming convention will correctly map the following tables:

```csharp
public class Product
{
   public string ProductID {get;set;}       // Primary key, no autoincrement
   public string Description {get;set}
   public decimal Price {get;set;}

   public IDataSet<OrderItem> {get;set;} // related using OrderItem.ProductID
}

public class Order 
{
   public int OrderID {get;set;}            // Primary key, autoincrement
   public DateTime Date {get;set;}
   
   public OrderItem[] OrderItems {get;set;} // Related using OrderItem.ProductID
}

public class OrderItem
{
   public int OrderItemID {get;set;}  // Primary key, Autoincrement
   public int OrderID {get;set;}      // Indexed
   public string ProductID {get;set;} // Indexed
   public int Qty {get;set;}

   public Order Order {get;set;}      // Related using "OrderID"
   public Product Product {get;set;}  // Related using "ProductID"
}

```