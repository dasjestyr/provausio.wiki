"Deserializes" a character-separate file into an object.

##Using a decorated object
Similar to how you would decorate a data object in Json.NET, you just need to create an object and decorate each property that you want mapped with `ArrayPropertyAttribute`

``` csharp

public class SampleClass
{
    [ArrayProperty(0)]
    public string Property1 { get; set; }

    [ArrayProperty(1)]
    public string Property2 { get; set; }
    
    // do not decorate if you want to ignore or if setting explicitly
    public bool Property3 { get; set; }
}

```

The integer parameter of `ArrayProperty` specifies the column in which the property value exists within each element of the string array.

###Usage

``` csharp

var dataArray = ""; // an array where each element represents a column in a single row
var parser = new StringArrayObjectMapper<SampleClass>();
var myDeserializedObject = parser.MapObject(dataArray);


```

##Explicit Mapping

``` csharp

var dataArray = ""; 
var parser = new StringArrayObjectMapper<SampleClass>();

// specify your mappings
parser.IndexMapper.AddPropertyIndex(0, t => t.Property1); // index 0 will be mapped to Property1
parser.IndexMapper.AddPropertyIndex(1, t => t.Property2);

var result = parser.MapObject(dataArray);

````

##Transforming before setting the property
Sometimes, you'll need to do something to the value before it can be set on the mapped property. For example, if your csv uses "Y" to indicate `true` and "N" to indicate `false`

``` csharp

var dataArray = "";
var parser = new StringArrayObjectMapper<SampleClass>();

// set mappings and transformation
parser.IndexMapper.AddProperty(2, t => t.Property3, value => value == "Y"); // will convert to boolean

var result = parser.MapObject(dataArray);

```

##Using column headers
In some cases, your csv may use the first row. If headers are available, just specify then as a second parameter

``` csharp

string[] columnHeaders = myHeaderArray;
string[] dataArray = myDataArray;
var parser = new StringArrayObjectMapper<SampleClass>();

var result = parser.MapObject(dataArray, columnHeaders); 

````
The mapper will attempt to match the column name with the property name. If it cannot make the match, it will skip the value.

##Other notes

- Null values in the csv will be ignored
- You may use any or all mapping methods. The mapping priority is Headers > Explicity > Decoration. Last match wins. For example, if you use headers and have a decoration on the property, the final value will be decided by the decoration.