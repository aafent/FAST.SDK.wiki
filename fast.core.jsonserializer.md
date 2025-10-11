[`< Back`](./)

---

# jsonSerializer

Namespace: FAST.Core

Wrapper to the JSON Serializer, using the FAST internal setup and compatibility 
 As it is ancient code, use the .NET Json serializer
 Original code (signatures) was the .NET Framework 1.0 SP1 back to December 2002

```csharp
public class jsonSerializer
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [jsonSerializer](./fast.core.jsonserializer)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Constructors

### **jsonSerializer()**

```csharp
public jsonSerializer()
```

## Methods

### **serialize(Object)**

```csharp
public string serialize(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **serialize(Object, Int32)**

```csharp
public string serialize(object obj, int maxJsonLength)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

`maxJsonLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **deserialize&lt;T&gt;(String)**

```csharp
public T deserialize<T>(string input)
```

#### Type Parameters

`T`<br>

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

T<br>

### **deserialize&lt;T&gt;(String, Int32)**

```csharp
public T deserialize<T>(string input, int maxJsonLength)
```

#### Type Parameters

`T`<br>

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`maxJsonLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

T<br>

### **deserialize(String, Type)**

```csharp
public object deserialize(string input, Type targetType)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`targetType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **deserializeObject(String)**

```csharp
public object deserializeObject(string input)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **registerConverters(IEnumerable&lt;Object&gt;)**

```csharp
public void registerConverters(IEnumerable<object> converters)
```

#### Parameters

`converters` [IEnumerable&lt;Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

---

[`< Back`](./)
