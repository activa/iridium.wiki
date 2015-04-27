If the data provider supports it (currently all SQL data providers do), you can execute raw queries on the database. For SQL providers, this means you can execute SQL queries directly on the database.

The following methods are available on the Vx.Context class:

* `int `**`Execute`**`(string sql, object parameters)`
* `IENumerable<T> `**`Query<T>`**`(string sql, object parameters)`
* `IEnumerable<Dictionary<string,object>> `**`Query`**`(string sql, object parameters)`
* `T `**`QueryScalar<T>`**`(string sql, object parameters)`
* `IEnumerable<T> `**`QueryScalars<T>`**`(string sql, object parameters)`

