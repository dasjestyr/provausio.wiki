The property filter allows you to specify which properties will be used in a search string. The apply() method will return an updated query or collection depending on what was supplied.

##Basic Usage

``` csharp

// initialize and set the query string and specify properties that will be used
var filter = new PropertyFilter<MyObject>("john smith"
  o => o.FirstName,
  o => o.LastName);
  
 var result = filter.Apply(myQuery);

```

or Include all properties

``` csharp

// initialize and set the query string and specify properties that will be used
var filter = new PropertyFilter<MyObject>("john smith");
filter.IncludeAll(); // all properties are included
  
 var result = filter.Apply(myQuery);

```

or Include incrementally

``` csharp

// initialize and set the query string and specify properties that will be used
var filter = new PropertyFilter<MyObject>("john smith");
filter.Include(o => o.Name);
filter.Include(o => o.Age, o => o.Location);
  
 var result = filter.Apply(myQuery);

```