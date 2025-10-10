[`< Back`](./index)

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

```csharp
public string getString(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getDateTime(String, DateTimeKind)**

```csharp
public Nullable<DateTime> getDateTime(string variable, DateTimeKind kind)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`kind` [DateTimeKind](https://docs.microsoft.com/en-us/dotnet/api/system.datetimekind)<br>

#### Returns

[Nullable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **getBoolean(String)**

```csharp
public bool getBoolean(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **getAsObject(Type, String, Boolean)**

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

```csharp
public void set(DbParameterCollection parameters, bool setBySourceColumn)
```

#### Parameters

`parameters` DbParameterCollection<br>

`setBySourceColumn` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **set(DbParameter, Boolean)**

```csharp
public void set(DbParameter parameter, bool setBySourceColumn)
```

#### Parameters

`parameter` DbParameter<br>

`setBySourceColumn` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **set(IDataRecord, Func&lt;String, Boolean&gt;)**

```csharp
public void set(IDataRecord source, Func<string, bool> fieldSelection)
```

#### Parameters

`source` IDataRecord<br>

`fieldSelection` [Func&lt;String, Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-2)<br>

### **setNull(String)**

```csharp
public void setNull(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **set(String, String)**

```csharp
public void set(string variable, string value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **set(String, DateTime)**

```csharp
public void set(string variable, DateTime value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **set(String, Boolean)**

```csharp
public void set(string variable, bool value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **set(String, Decimal)**

```csharp
public void set(string variable, decimal value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Decimal](https://docs.microsoft.com/en-us/dotnet/api/system.decimal)<br>

### **set(String, Nullable&lt;Decimal&gt;)**

```csharp
public void set(string variable, Nullable<decimal> value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Nullable&lt;Decimal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **set(String, Int32)**

```csharp
public void set(string variable, int value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **set(String, Int64)**

```csharp
public void set(string variable, long value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>

### **set(String, Int16)**

```csharp
public void set(string variable, short value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Int16](https://docs.microsoft.com/en-us/dotnet/api/system.int16)<br>

### **set(String, Nullable&lt;Double&gt;)**

```csharp
public void set(string variable, Nullable<double> value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Nullable&lt;Double&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **set(String, Double)**

```csharp
public void set(string variable, double value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

### **setAny(String, Object)**

```csharp
public void setAny(string variable, object value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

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

[`< Back`](./index)
