[`< Back`](./)

---

# javaScriptSerializer

Namespace: FAST.Core

```csharp
public class javaScriptSerializer : jsonSerializer
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [jsonSerializer](./fast.core.jsonserializer) → [javaScriptSerializer](./fast.core.javascriptserializer)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Constructors

### **javaScriptSerializer()**

```csharp
public javaScriptSerializer()
```

## Methods

### **Serialize(Object)**

```csharp
public string Serialize(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Serialize(Object, Int32)**

```csharp
public string Serialize(object obj, int maxJsonLength)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

`maxJsonLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Deserialize&lt;T&gt;(String)**

```csharp
public T Deserialize<T>(string input)
```

#### Type Parameters

`T`<br>

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

T<br>

### **Deserialize&lt;T&gt;(String, Int32)**

```csharp
public T Deserialize<T>(string input, int maxJsonLength)
```

#### Type Parameters

`T`<br>

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`maxJsonLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

T<br>

### **Deserialize(String, Type)**

```csharp
public object Deserialize(string input, Type targetType)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`targetType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **DeserializeObject(String)**

```csharp
public object DeserializeObject(string input)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **RegisterConverters(IEnumerable&lt;Object&gt;)**

```csharp
public void RegisterConverters(IEnumerable<object> converters)
```

#### Parameters

`converters` [IEnumerable&lt;Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

---

[`< Back`](./)
