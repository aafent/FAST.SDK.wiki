[`< Back`](./)

---

# variablesValue

Namespace: FAST.Core

Helping class to get values from an IvariablesContainer easy
 Class can be customized by inheritance and virtual elements

```csharp
public class variablesValue : IvariablesContainer
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [variablesValue](./fast.core.variablesvalue)<br>
Implements [IvariablesContainer](./fast.core.ivariablescontainer)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **wasQuotableType**

Check if the last used variable was quotable 
 Quotable types are the values need quotes like strings,dates etc

```csharp
public bool wasQuotableType { get; protected set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **variablesValue(IvariablesContainer)**

Contractor taking variables from a container

```csharp
public variablesValue(IvariablesContainer variables)
```

#### Parameters

`variables` [IvariablesContainer](./fast.core.ivariablescontainer)<br>
The variables container

### **variablesValue(IEnumerable&lt;FastKeyValuePair&lt;String, String&gt;&gt;)**

Construct by using a key value pair of strings as name and value

```csharp
public variablesValue(IEnumerable<FastKeyValuePair<string, string>> variables)
```

#### Parameters

`variables` [IEnumerable&lt;FastKeyValuePair&lt;String, String&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
Enumerable key value pair of strings

### **variablesValue(variablesAndAttributes)**

Construct copying variablesAndAttributes object

```csharp
public variablesValue(variablesAndAttributes varAndAttr)
```

#### Parameters

`varAndAttr` [variablesAndAttributes](./fast.strings.variablesandattributes)<br>

## Methods

### **getByte(String)**

Get a Byte value

```csharp
public byte getByte(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Byte](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

### **getInt16(String)**

Get an Int16 value

```csharp
public short getInt16(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Int16](https://docs.microsoft.com/en-us/dotnet/api/system.int16)<br>

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

### **getInt(String)**

Get an Int32 value

```csharp
public int getInt(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

### **getLong(String)**

Get an Int64 value

```csharp
public long getLong(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

### **getDecimal(String)**

Get a Decimal value

```csharp
public decimal getDecimal(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Decimal](https://docs.microsoft.com/en-us/dotnet/api/system.decimal)<br>

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

### **getDouble(String)**

Get a Double value

```csharp
public double getDouble(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

### **getString(String)**

Get a string value

```csharp
public string getString(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getDateTime(String, DateTimeKind)**

Get a DateTime value

```csharp
public Nullable<DateTime> getDateTime(string variable, DateTimeKind kind)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`kind` [DateTimeKind](https://docs.microsoft.com/en-us/dotnet/api/system.datetimekind)<br>

#### Returns

[Nullable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **getBoolean(String)**

Get a Boolean value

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

Get a variable as object

```csharp
public object getAsObject(Type type, string variable, bool nullable)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`nullable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **set(DbParameterCollection, Boolean)**

Set values from a DbParameterCollection

```csharp
public void set(DbParameterCollection parameters, bool setBySourceColumn)
```

#### Parameters

`parameters` DbParameterCollection<br>

`setBySourceColumn` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **set(DbParameter, Boolean)**

Set value from a DbParameter

```csharp
public void set(DbParameter parameter, bool setBySourceColumn)
```

#### Parameters

`parameter` DbParameter<br>

`setBySourceColumn` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

### **set(IDataRecord, Func&lt;String, Boolean&gt;)**

Set values from a IDataRecord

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

Set a string value

```csharp
public void set(string variable, string value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **set(String, DateTime)**

Set a DateTime value

```csharp
public void set(string variable, DateTime value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **set(String, Boolean)**

Set a Boolean value

```csharp
public void set(string variable, bool value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **set(String, Decimal)**

Set a Decimal value

```csharp
public void set(string variable, decimal value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Decimal](https://docs.microsoft.com/en-us/dotnet/api/system.decimal)<br>

### **set(String, Nullable&lt;Decimal&gt;)**

Set a nullable Decimal value

```csharp
public void set(string variable, Nullable<decimal> value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Nullable&lt;Decimal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **set(String, Int32)**

Set an Int32 value

```csharp
public void set(string variable, int value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **set(String, Int64)**

Set an Int64 value

```csharp
public void set(string variable, long value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>

### **set(String, Int16)**

Set a nullable Int32 value

```csharp
public void set(string variable, short value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Int16](https://docs.microsoft.com/en-us/dotnet/api/system.int16)<br>

### **set(String, Nullable&lt;Double&gt;)**

Set a nullable Int16 value

```csharp
public void set(string variable, Nullable<double> value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Nullable&lt;Double&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **set(String, Double)**

Set a Double value

```csharp
public void set(string variable, double value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

### **setAny(String, Object)**

Set a nullable Double value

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

Set values from the input as arguments objects, by following the specified policy.

```csharp
public void setFromObjects(setFromObjectsPolicy policy, Object[] args)
```

#### Parameters

`policy` [setFromObjectsPolicy](./fast.core.setfromobjectspolicy)<br>
The policy

`args` [Object[]](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The array object objects

### **isVariable(String)**

Check if a specific name is a variable

```csharp
public bool isVariable(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The name to check

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Boolean, true if the name is a variable

---

[`< Back`](./)
