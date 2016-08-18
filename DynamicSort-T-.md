##Basic Usage
You really just need to specify the strings that will be recognized as ascending and descending keys, then specify the property on which the collection will be ordered. The return value will be either an updated `IQueryable<T>` depending on what was provided.

``` csharp

// initialize and designate fallback order by asc
var sort = new DynamicSort<T>(o => o.Name); 

// specify the strings for asc and desc that will be used for the specified property
sort.AddKey("name", "name desc", o => o.Name); 

var result = sort.Apply(myOriginalQuery);

```

##Multiple order by
The syntax is the same, but you can continue to add properties in the order that they will be used to order

``` csharp
var sort = new DynamicSort<T>(o => o.Name); 

// order by name, then by age, then by location
sort.AddKey("name", "name desc", o => o.Name, o => o.Age, o => o.Location); 

var result = sort.Apply(myOriginalQuery);

```