There are 2 methods available to store an object in the database:

* `Save(obj, bool saveRelations = false, bool create = false)`
* `Create(obj)`

Both methods are defined on the DataSet<T> class and on the Vx.Context class. It makes no difference which one you use. Save() will create a new record in the database if needed, but only if there is a primary key with auto-increment enabled. If so, a new record will be created if the primary key field is null or 0. If there's no auto-increment primary key (for example a string primary key), you need to tell the Save() method to create a new record by calling `Save(obj, create = true)`.

The Create() method is a convenience method that is equivalent to `Save(obj, create = true)`.

