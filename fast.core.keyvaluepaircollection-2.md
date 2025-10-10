[`< Back`](./index)

---

# keyValuePairCollection&lt;KType, VType&gt;

Namespace: FAST.Core

```csharp
public class keyValuePairCollection<KType, VType> : IvariablesContainer
```

#### Type Parameters

`KType`<br>

`VType`<br>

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

```csharp
public keyValuePairCollection(IEnumerable<FastKeyValuePair<KType, VType>> keyValuesPair)
```

#### Parameters

`keyValuesPair` IEnumerable&lt;FastKeyValuePair&lt;KType, VType&gt;&gt;<br>

### **keyValuePairCollection(IEnumerable&lt;Tuple&lt;KType, VType&gt;&gt;)**

```csharp
public keyValuePairCollection(IEnumerable<Tuple<KType, VType>> tuples)
```

#### Parameters

`tuples` IEnumerable&lt;Tuple&lt;KType, VType&gt;&gt;<br>

### **keyValuePairCollection(IEnumerable&lt;stringsPair&gt;)**

```csharp
public keyValuePairCollection(IEnumerable<stringsPair> stringPairs)
```

#### Parameters

`stringPairs` [IEnumerable&lt;stringsPair&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

## Methods

### **getValue(KType)**

```csharp
public VType getValue(KType key)
```

#### Parameters

`key` KType<br>

#### Returns

VType<br>

### **setValue(KType, VType)**

```csharp
public void setValue(KType key, VType value)
```

#### Parameters

`key` KType<br>

`value` VType<br>

### **setOrAddValue(KType, VType)**

```csharp
public void setOrAddValue(KType key, VType value)
```

#### Parameters

`key` KType<br>

`value` VType<br>

### **copyValuesTo&lt;U&gt;(U, String)**

```csharp
public void copyValuesTo<U>(U dest, string commaListFieldNamesExceptions)
```

#### Type Parameters

`U`<br>

#### Parameters

`dest` U<br>

`commaListFieldNamesExceptions` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **clear()**

```csharp
public void clear()
```

### **toList()**

```csharp
public List<FastKeyValuePair<KType, VType>> toList()
```

#### Returns

List&lt;FastKeyValuePair&lt;KType, VType&gt;&gt;<br>

### **toDictionary()**

```csharp
public Dictionary<KType, VType> toDictionary()
```

#### Returns

Dictionary&lt;KType, VType&gt;<br>

### **toStringPairCollection()**

```csharp
public IEnumerable<stringsPair> toStringPairCollection()
```

#### Returns

[IEnumerable&lt;stringsPair&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **toTuplesCollection()**

```csharp
public IEnumerable<Tuple<KType, VType>> toTuplesCollection()
```

#### Returns

IEnumerable&lt;Tuple&lt;KType, VType&gt;&gt;<br>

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

### **isVariable(String)**

```csharp
public bool isVariable(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **setAny(String, Object)**

```csharp
public void setAny(string variable, object value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

---

[`< Back`](./index)
