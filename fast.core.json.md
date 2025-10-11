[`< Back`](./)

---

# json

Namespace: FAST.Core

Wrapper to the JSON Serializer, using the FAST internal setup
 As it is ancient code, use the .NET Json serializer
 Original code (signatures) was the .NET Framework 1.0 SP1 back to December 2002

```csharp
public class json
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [json](./fast.core.json)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **objectToSerialize**

```csharp
public object objectToSerialize { set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **alreadySerializedObject**

```csharp
public string alreadySerializedObject { set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **json()**

```csharp
public json()
```

## Methods

### **ToString()**

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **toObject&lt;T&gt;()**

```csharp
public T toObject<T>()
```

#### Type Parameters

`T`<br>

#### Returns

T<br>

### **toAnyObject()**

```csharp
public object toAnyObject()
```

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **toFile(String)**

```csharp
public void toFile(string filePath)
```

#### Parameters

`filePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **fromString(String)**

```csharp
public static json fromString(string jsonString)
```

#### Parameters

`jsonString` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[json](./fast.core.json)<br>

### **fromObjectCache(objectCache)**

```csharp
public static json fromObjectCache(objectCache cache)
```

#### Parameters

`cache` [objectCache](./fast.core.objectcache)<br>

#### Returns

[json](./fast.core.json)<br>

### **fromFile(String, String)**

```csharp
public static json fromFile(string filePath, string encodingName)
```

#### Parameters

`filePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`encodingName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[json](./fast.core.json)<br>

### **toJson(Object)**

```csharp
public static json toJson(object objectToSerialize)
```

#### Parameters

`objectToSerialize` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[json](./fast.core.json)<br>

### **convert&lt;T&gt;(Object)**

```csharp
public static T convert<T>(object anyObject)
```

#### Type Parameters

`T`<br>

#### Parameters

`anyObject` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

T<br>

### **javaScriptSerializerINSTANCE()**

```csharp
public static javaScriptSerializer javaScriptSerializerINSTANCE()
```

#### Returns

[javaScriptSerializer](./fast.core.javascriptserializer)<br>

---

[`< Back`](./)
