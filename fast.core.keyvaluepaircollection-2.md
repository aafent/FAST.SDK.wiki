[`< Back`](./)

---

# keyValuePairCollection&lt;KType, VType&gt;

Namespace: FAST.Core

A collection of key-value pairs with fast access by key.
 Is also an IvariablesContainer for easy integration with other FAST components.

```csharp
public class keyValuePairCollection<KType, VType> : IvariablesContainer
```

#### Type Parameters

`KType`<br>
Key type

`VType`<br>
Value type

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [keyValuePairCollection&lt;KType, VType&gt;](./fast.core.keyvaluepaircollection-2)<br>
Implements [IvariablesContainer](./fast.core.ivariablescontainer)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [DefaultMemberAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.defaultmemberattribute)

## Properties

### **Item**

```csharp
public VType Item { get; set; }
```

#### Property Value

VType<br>

## Constructors

### **keyValuePairCollection(IEnumerable&lt;FastKeyValuePair&lt;KType, VType&gt;&gt;)**

Constructor without arguments

```csharp
public keyValuePairCollection(IEnumerable<FastKeyValuePair<KType, VType>> keyValuesPair)
```

#### Parameters

`keyValuesPair` IEnumerable&lt;FastKeyValuePair&lt;KType, VType&gt;&gt;<br>

### **keyValuePairCollection(IEnumerable&lt;Tuple&lt;KType, VType&gt;&gt;)**

Constructor with tuples as arguments

```csharp
public keyValuePairCollection(IEnumerable<Tuple<KType, VType>> tuples)
```

#### Parameters

`tuples` IEnumerable&lt;Tuple&lt;KType, VType&gt;&gt;<br>

### **keyValuePairCollection(IEnumerable&lt;stringsPair&gt;)**

Constructor with stringsPair as arguments

```csharp
public keyValuePairCollection(IEnumerable<stringsPair> stringPairs)
```

#### Parameters

`stringPairs` [IEnumerable&lt;stringsPair&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

## Methods

### **getValue(KType)**

Get a value by key

```csharp
public VType getValue(KType key)
```

#### Parameters

`key` KType<br>

#### Returns

VType<br>

### **setValue(KType, VType)**

Set a value by key

```csharp
public void setValue(KType key, VType value)
```

#### Parameters

`key` KType<br>

`value` VType<br>

### **setOrAddValue(KType, VType)**

Set a value by key or add the key-value pair if the key does not exist

```csharp
public void setOrAddValue(KType key, VType value)
```

#### Parameters

`key` KType<br>

`value` VType<br>

### **copyValuesTo&lt;U&gt;(U, String)**

Copy values to an object properties/fields with the same names as keys in the collection

```csharp
public void copyValuesTo<U>(U dest, string commaListFieldNamesExceptions)
```

#### Type Parameters

`U`<br>

#### Parameters

`dest` U<br>

`commaListFieldNamesExceptions` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Exceptions

[NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/system.notsupportedexception)<br>

### **clear()**

Clear all key-value pairs

```csharp
public void clear()
```

### **toList()**

Get all key-value pairs as List

```csharp
public List<FastKeyValuePair<KType, VType>> toList()
```

#### Returns

List&lt;FastKeyValuePair&lt;KType, VType&gt;&gt;<br>

### **toDictionary()**

Create a Dictionary having as key the left value and as value the right value

```csharp
public Dictionary<KType, VType> toDictionary()
```

#### Returns

Dictionary&lt;KType, VType&gt;<br>

### **toStringPairCollection()**

Get all key-value pairs as collection of stringsPair

```csharp
public IEnumerable<stringsPair> toStringPairCollection()
```

#### Returns

[IEnumerable&lt;stringsPair&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **toTuplesCollection()**

Get all key-value pairs as collection of Tuples

```csharp
public IEnumerable<Tuple<KType, VType>> toTuplesCollection()
```

#### Returns

IEnumerable&lt;Tuple&lt;KType, VType&gt;&gt;<br>

### **getAsObject(Type, String, Boolean)**

Get a variable value as object

```csharp
public object getAsObject(Type type, string variable, bool nullable)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`nullable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **isVariable(String)**

Check if a variable exists

```csharp
public bool isVariable(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **setAny(String, Object)**

Set a variable value

```csharp
public void setAny(string variable, object value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

---

[`< Back`](./)
