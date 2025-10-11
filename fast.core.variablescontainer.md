[`< Back`](./)

---

# variablesContainer

Namespace: FAST.Core

A container for named variables. 
 This class implements IvariablesContainer and InamedVariablesContainer
 It is one of the most used classes in FAST

```csharp
public class variablesContainer : IvariablesContainer, InamedVariablesContainer
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [variablesContainer](./fast.core.variablescontainer)<br>
Implements [IvariablesContainer](./fast.core.ivariablescontainer), [InamedVariablesContainer](./fast.core.inamedvariablescontainer)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), XmlRootAttribute

## Fields

### **variables**

The internal list of variables

```csharp
public List<stringsPair> variables;
```

## Properties

### **wasQuotableType**

Indicates if the last set variable was of a quotable type (string, datetime)

```csharp
public bool wasQuotableType { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **variablesContainer()**

Constructor without arguments

```csharp
public variablesContainer()
```

### **variablesContainer(variablesContainer)**

Construct by copying variables from another container

```csharp
public variablesContainer(variablesContainer copyFrom)
```

#### Parameters

`copyFrom` [variablesContainer](./fast.core.variablescontainer)<br>

### **variablesContainer(InamedVariablesContainer)**

Construct by copying variables from a container

```csharp
public variablesContainer(InamedVariablesContainer vars)
```

#### Parameters

`vars` [InamedVariablesContainer](./fast.core.inamedvariablescontainer)<br>

### **variablesContainer(IEnumerable&lt;FastKeyValuePair&lt;String, String&gt;&gt;)**

Construct by using a key value pair of strings as name and value

```csharp
public variablesContainer(IEnumerable<FastKeyValuePair<string, string>> variables)
```

#### Parameters

`variables` [IEnumerable&lt;FastKeyValuePair&lt;String, String&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
Enumerable key value pair of strings

## Methods

### **reset()**

Reset the container by removing all variables

```csharp
public void reset()
```

### **clearVariables()**

Clear all variable values

```csharp
public void clearVariables()
```

### **set(DbParameterCollection, Boolean)**

Set multiple parameters from a DbParameterCollection

```csharp
public void set(DbParameterCollection parameters, bool setBySourceColumn)
```

#### Parameters

`parameters` DbParameterCollection<br>

`setBySourceColumn` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **set(DbParameter, Boolean)**

Set a single parameter from a DbParameter

```csharp
public void set(DbParameter parameter, bool setBySourceColumn)
```

#### Parameters

`parameter` DbParameter<br>

`setBySourceColumn` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

### **set(IDataRecord, Func&lt;String, Boolean&gt;)**

Set multiple variables from a data record

```csharp
public void set(IDataRecord source, Func<string, bool> fieldSelection)
```

#### Parameters

`source` IDataRecord<br>

`fieldSelection` [Func&lt;String, Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-2)<br>

### **setNull(String)**

Set a variable to null

```csharp
public void setNull(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **set(String, String)**

Set a variable to a string value

```csharp
public void set(string variable, string value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **set(String, DateTime)**

Set a variable to a DateTime value

```csharp
public void set(string variable, DateTime value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **set(String, Boolean)**

Set a variable to a boolean value

```csharp
public void set(string variable, bool value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **set(String, Decimal)**

Set a variable to a byte value

```csharp
public void set(string variable, decimal value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Decimal](https://docs.microsoft.com/en-us/dotnet/api/system.decimal)<br>

### **set(String, Nullable&lt;Decimal&gt;)**

Set a variable to a nullable decimal value

```csharp
public void set(string variable, Nullable<decimal> value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Nullable&lt;Decimal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **set(String, Int32)**

Set a variable to an int value

```csharp
public void set(string variable, int value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **set(String, Int64)**

Set a variable to a long value

```csharp
public void set(string variable, long value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>

### **set(String, Int16)**

Set a variable to a nullable int value

```csharp
public void set(string variable, short value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Int16](https://docs.microsoft.com/en-us/dotnet/api/system.int16)<br>

### **set(String, Nullable&lt;Double&gt;)**

Set a variable to a nullable int value

```csharp
public void set(string variable, Nullable<double> value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Nullable&lt;Double&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **set(String, Double)**

Set a variable to a double value

```csharp
public void set(string variable, double value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

### **setAny(String, Object)**

Set a variable to a byte value

```csharp
public void setAny(string variable, object value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

### **setAnyOnce(String, Object)**

Set the value only once. 
 Do not set if the variable exists

```csharp
public void setAnyOnce(string variable, object value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The variable name

`value` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The value

### **setFromObjects(setFromObjectsPolicy, Object[])**

Set multiple values from the input objects properties

```csharp
public void setFromObjects(setFromObjectsPolicy policy, Object[] args)
```

#### Parameters

`policy` [setFromObjectsPolicy](./fast.core.setfromobjectspolicy)<br>
The setting policy

`args` [Object[]](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The object to extract from the values

### **getByte(String)**

```csharp
public byte getByte(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Byte](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

### **getInt16(String)**

```csharp
public short getInt16(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Int16](https://docs.microsoft.com/en-us/dotnet/api/system.int16)<br>

### **getInt(String)**

```csharp
public int getInt(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **getLong(String)**

```csharp
public long getLong(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>

### **getDecimal(String)**

```csharp
public decimal getDecimal(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Decimal](https://docs.microsoft.com/en-us/dotnet/api/system.decimal)<br>

### **getDouble(String)**

```csharp
public double getDouble(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

### **getString(String)**

Get a variable as a string

```csharp
public string getString(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getDateTime(String, DateTimeKind)**

Get a variable as a nullable DateTime

```csharp
public Nullable<DateTime> getDateTime(string variable, DateTimeKind kind)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`kind` [DateTimeKind](https://docs.microsoft.com/en-us/dotnet/api/system.datetimekind)<br>

#### Returns

[Nullable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **getBoolean(String)**

Get a variable as a boolean

```csharp
public bool getBoolean(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

### **getAsObject(Type, String, Boolean)**

Get a variable as an object of the specified type

```csharp
public object getAsObject(Type type, string variable, bool nullable)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`nullable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

### **hasAnyVariable(String)**

Check if the input string contains any variable pattern {varname}

```csharp
public bool hasAnyVariable(string stringToTest)
```

#### Parameters

`stringToTest` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isVariable(String)**

Check if the input string is a variable name

```csharp
public bool isVariable(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **copyVariablesTo(variablesContainer)**

Copy the inner variables to the input buffer

```csharp
public void copyVariablesTo(variablesContainer otherVariables)
```

#### Parameters

`otherVariables` [variablesContainer](./fast.core.variablescontainer)<br>
The input variables buffer

### **copyVariablesFrom(InamedVariablesContainer)**

Copy variables from variables container into the buffer

```csharp
public void copyVariablesFrom(InamedVariablesContainer source)
```

#### Parameters

`source` [InamedVariablesContainer](./fast.core.inamedvariablescontainer)<br>
Source named variables container

### **stringsPairList()**

Get the internal list of string pairs

```csharp
public List<stringsPair> stringsPairList()
```

#### Returns

[List&lt;stringsPair&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

### **keyList(String, String)**

Get a list of keys from a variable that contains a delimited list of keys

```csharp
public List<string> keyList(string keyListVariableName, string delimiter)
```

#### Parameters

`keyListVariableName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`delimiter` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[List&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

### **toJson()**

Convert the variables container to a json object

```csharp
public json toJson()
```

#### Returns

[json](./fast.core.json)<br>

### **getVariableNames()**

Get all variable names

```csharp
public String[] getVariableNames()
```

#### Returns

[String[]](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String array with the names

---

[`< Back`](./)
