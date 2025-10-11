[`< Back`](./)

---

# dataMappingOptions

Namespace: FAST.Data

Data mapping options, 
 Use to pass parameters and hold the passed expression

```csharp
public class dataMappingOptions : IdataMappingAddOnsCollection
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [dataMappingOptions](./fast.data.datamappingoptions)<br>
Implements [IdataMappingAddOnsCollection](./fast.data.idatamappingaddonscollection)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **overrideDirectionFromExpression**

if True, the argument definitionDirection will be overwritten by the expression 
 default is false

```csharp
public bool overrideDirectionFromExpression { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **forceParsing**

Force parsing before each mapping

```csharp
public bool forceParsing { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **addOns**

Add-Ons methods

```csharp
public Dictionary<string, Func<string, object, object>> addOns { get; private set; }
```

#### Property Value

[Dictionary&lt;String, Func&lt;String, Object, Object&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>

## Constructors

### **dataMappingOptions()**

```csharp
public dataMappingOptions()
```

## Methods

### **reset()**

Reset the parsing metadata

```csharp
public void reset()
```

### **add(String, Func&lt;String, Object, Object&gt;)**

Add an identifier/mapping-command to the add-ons

```csharp
public void add(string name, Func<string, object, object> addOnMethod)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The name identifier

`addOnMethod` [Func&lt;String, Object, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-3)<br>
The delegate, string is the arguments to the mehtods, object is the input value and returns an object with the output value

---

[`< Back`](./)
