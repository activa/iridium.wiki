#### Writing objects

There are 2 methods available to store an object in the database:

* `Save(T obj, bool saveRelations = false, bool create = false)`
* `Create(T obj)`

Both methods are defined on the DataSet<T> class and on the Vx.Context class. It makes no difference which one you use. Save() will create a new record in the database if needed, but only if there is a primary key with auto-increment enabled. If so, a new record will be created if the primary key field is null or 0. If there's no auto-increment primary key (for example a string primary key), you need to tell the Save() method to create a new record by calling `Save(obj, create = true)`.

The Create() method is a convenience method that is equivalent to `Save(obj, create = true)`.

#### Reading objects

The following methods are available to read a single object from the database:

* `T Read(object key)`
* `T Load(T obj, object key)`

`Read()` will read a single object with the given primary key. If the object doesn't exist, `null` will be returned. Load() will load data from the database for the given primary key and store it in the object. This is generally not used very often, except in case you have fields in the object that are not mapped to database fields.

Examples:
```csharp
Customer customer = dbContext.Read(customerId);
//
Customer customer = new Customer();

customer.Load(customer, customerId);
```

There's one additional method to read a single object, and it takes a filter expression as the only parameter:

* `T Read(expression)`

This is exactly the same as calling DataSet<T>.FirstOrDefault(filter).

Example:
```csharp
Customer customer = dbContext.Read(c => c.SSN == "999-99-9999");
```

#### Deleting objects

*(to be completed)*

#### Using ActiveRecord extensions

To make it easier to work with the methods discussed above, you can use extension methods to read, save and delete objects:

```csharp
Customer customer = new Customer() { ... };

customer.Save(); // is equivalent to dbContext.Save(customer)

customer.Delete(); // is equivalent to dbContext.Delete(customer)
```

To be able to use those extension methods, your object classes should implement the `IEntity` interface. The interface doesn't have any methods as it is just a marker to tell Velox.DB that it should add extension methods to your classes.

