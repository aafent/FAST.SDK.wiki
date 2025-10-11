[`< Back`](./)

---

# baseSerializer

Namespace: FAST.Core

Base serializer class to handle XML and JSON serialization and deserialization

```csharp
public class baseSerializer
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [baseSerializer](./fast.core.baseserializer)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Fields

### **newtonsoftJson**

```csharp
public bool newtonsoftJson;
```

## Constructors

### **baseSerializer()**

```csharp
public baseSerializer()
```

## Methods

### **deserialize(Type, String, String)**

```csharp
public object deserialize(Type objectType, string xmlFilePath, string contexDescription)
```

#### Parameters

`objectType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`xmlFilePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`contexDescription` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **serialize(Object, Type, String, String)**

```csharp
public void serialize(object objectToSerialize, Type objectType, string xmlFilePath, string contexDescription)
```

#### Parameters

`objectToSerialize` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

`objectType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`xmlFilePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`contexDescription` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **serialize(Object, Type, TextWriter, String)**

```csharp
public void serialize(object objectToSerialize, Type objectType, TextWriter writer, string contexDescription)
```

#### Parameters

`objectToSerialize` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

`objectType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`writer` [TextWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.textwriter)<br>

`contexDescription` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **deserialize(Type, TextReader, String)**

```csharp
public object deserialize(Type objectType, TextReader reader, string contexDescription)
```

#### Parameters

`objectType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`reader` [TextReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.textreader)<br>

`contexDescription` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **jsonDeserialize&lt;T&gt;(String)**

```csharp
public T jsonDeserialize<T>(string json)
```

#### Type Parameters

`T`<br>

#### Parameters

`json` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

T<br>

### **jsonSerialize&lt;T&gt;(T)**

```csharp
public string jsonSerialize<T>(T objectToSerialize)
```

#### Type Parameters

`T`<br>

#### Parameters

`objectToSerialize` T<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **convert&lt;T&gt;(Object)**

```csharp
public static T convert<T>(object obj)
```

#### Type Parameters

`T`<br>

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

T<br>

---

[`< Back`](./)
