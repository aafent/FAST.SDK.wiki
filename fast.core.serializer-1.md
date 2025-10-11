[`< Back`](./)

---

# serializer&lt;T&gt;

Namespace: FAST.Core

```csharp
public class serializer<T> : baseSerializer, IFastGlobalsSupport, IFastGlobalsUsingOnlySupport
```

#### Type Parameters

`T`<br>

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [baseSerializer](./fast.core.baseserializer) → [serializer&lt;T&gt;](./fast.core.serializer-1)<br>
Implements [IFastGlobalsSupport](./fast.core.ifastglobalssupport), [IFastGlobalsUsingOnlySupport](./fast.core.ifastglobalsusingonlysupport)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Fields

### **newtonsoftJson**

```csharp
public bool newtonsoftJson;
```

## Constructors

### **serializer(IFastGlobals)**

```csharp
public serializer(IFastGlobals globals)
```

#### Parameters

`globals` [IFastGlobals](./fast.core.ifastglobals)<br>

## Methods

### **serialize(T, Enum, String)**

```csharp
public void serialize(T objectToSerialize, Enum file, string contextDescription)
```

#### Parameters

`objectToSerialize` T<br>

`file` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

`contextDescription` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **serialize(T, Enum, Enum, String)**

```csharp
public void serialize(T objectToSerialize, Enum file, Enum version, string contextDescription)
```

#### Parameters

`objectToSerialize` T<br>

`file` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

`version` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

`contextDescription` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **serialize(T, Enum, String, String)**

```csharp
public void serialize(T objectToSerialize, Enum location, string fileName, string contextDescription)
```

#### Parameters

`objectToSerialize` T<br>

`location` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`contextDescription` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **serialize(T, String, String)**

```csharp
public void serialize(T objectToSerialize, string fullPathName, string contextDescription)
```

#### Parameters

`objectToSerialize` T<br>

`fullPathName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`contextDescription` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **deserialize(Enum, String)**

```csharp
public T deserialize(Enum file, string contextDescription)
```

#### Parameters

`file` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

`contextDescription` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

T<br>

### **deserialize(Enum, Enum, String)**

```csharp
public T deserialize(Enum file, Enum version, string contextDescription)
```

#### Parameters

`file` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

`version` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

`contextDescription` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

T<br>

### **deserialize(Enum, String, String)**

```csharp
public T deserialize(Enum location, string fileName, string contextDescription)
```

#### Parameters

`location` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`contextDescription` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

T<br>

### **deserialize(String, String)**

```csharp
public T deserialize(string fullpathName, string contextDescription)
```

#### Parameters

`fullpathName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`contextDescription` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

T<br>

### **jsonDeserialize(String)**

```csharp
public T jsonDeserialize(string json)
```

#### Parameters

`json` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

T<br>

### **jsonSerialize(T)**

```csharp
public string jsonSerialize(T objectToSerialize)
```

#### Parameters

`objectToSerialize` T<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **bindFastGlobalsFrom(IFastGlobals)**

```csharp
public void bindFastGlobalsFrom(IFastGlobals globals)
```

#### Parameters

`globals` [IFastGlobals](./fast.core.ifastglobals)<br>

### **bindFastGlobalsTo(IFastGlobalsSupport)**

```csharp
public void bindFastGlobalsTo(IFastGlobalsSupport otherObject)
```

#### Parameters

`otherObject` [IFastGlobalsSupport](./fast.core.ifastglobalssupport)<br>

### **serializeToFile(T, String, String)**

```csharp
public static void serializeToFile(T obj, string filePath, string contextDescription)
```

#### Parameters

`obj` T<br>

`filePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`contextDescription` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **deserializeFromFile(String, String)**

```csharp
public static T deserializeFromFile(string filePath, string contextDescription)
```

#### Parameters

`filePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`contextDescription` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

T<br>

---

[`< Back`](./)
