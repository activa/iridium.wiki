Velox.DB supports two types of relations:
* [ManyToOne](#many-to-one)
* [OneToMany](#one-to-many)

One-To-One relations can be defined by creating a Many-To-One relation on both related classes.

##### Many-To-One
To define a many-to-one relation, create a field or property of the related class and either mark it with the `[Relation]` attribute or have the related class implement the `IEntity` interface:

```csharp
public class Order
{
   //...
   public int CustomerID;

   [Relation] // optional if Customer implements IEntity
   public Customer Customer {get;set;}
}
```

The default naming convention is for the relation key to be the same name as the primary key of the related class. This can be overriden with properties of the [Relation] attribute. For example, `[Relation(LocalKey="CustID")]`. _LocalKey_ refers to the field name in the class itself, not the related class.

##### One-To-Many

To define a one-to-many relation, create a collection (enumerable) field or property of the related class and either mark it with the `[Relation]` attribute or make the field of type IDataSet<T>:

```csharp
public class Customer
{
   //....
   [Relation]
   public IEnumerable<Order> Orders {get;set;}
}

// or

public class Customer
{
   //....

   // no attribute required
   public IDataSet<Order> Orders {get;set;}
}
```

The default naming convention is for the relation key in the related class to be the same name as the primary key of the declaring class. This can be overriden with properties of the [Relation] attribute. For example, `[Relation(ForeignKey="CustID")]`. _ForeignKey_ refers to the field name in related class.
