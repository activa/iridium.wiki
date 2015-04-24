### Constructors

#####`Vx.Context(IDataProvider dataProvider)`

Creates a data context for the given data provider.

### Methods

#####`DataSet<T>()`

Returns `IDataSet<T>`

Returns a dataset for the given class type.

#####`CreateTable<T>(bool recreateTable = false, bool recreateIndexes = false)`

Creates a table in the database for the given class type.

|Parameter|Type|Description|
|---------|----|-----------|
|recreateTable|bool|if true, the table will be dropped and recreated|
|recreateIndexes|bool|if true, the indexes will be rebuilt|
