* Constructors
  * [`Vx.Context()`](#vxcontextidataproviderdataprovider)
* Methods
  * [`DataSet<T>()`](#datasett)
  * [`CreateTable<T>(...)`](#createtablet)
  * [`Read<T>(key)`](#readtkey)

## Constructors

####`Vx.Context(IDataProvider dataProvider)`

Creates a data context for the given data provider.

---

## Methods

####`DataSet<T>()`

######Signature
`IDataSet<T> DataSet<T>()`

######Parameters
None

######Description
Returns a dataset for the given class type.

---
####`CreateTable<T>(...)`

######Signature
`IDataSet<T> CreateTable<T>(bool recreateTable = false, bool recreateIndexes = false)`

######Parameters

|Parameter|Type|Description|
|---------|----|-----------|
|recreateTable|bool|if true, the table will be dropped and recreated|
|recreateIndexes|bool|if true, the indexes will be rebuilt|

######Description

Creates a table in the database for the given class type.

---

####`Read<T>(key)`

* `T Read<T>(object key, params Expression<Func<T, object>>[] relationsToLoad)`

######Parameters

|Parameter|Type|Description|
|---------|----|-----------|
key|object|Primary key value. For objects with a single primary key, this should be a single value of the same type as the primary key. For objects with a composite primary key, an anonymous object with properties having the same names as the primary keys should be passed
relationsToLoad|lambda|one ore more relations to load