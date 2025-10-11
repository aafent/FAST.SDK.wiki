[`< Back`](./)

---

# exceptionContainer

Namespace: FAST.Logging

```csharp
public class exceptionContainer
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [exceptionContainer](./fast.logging.exceptioncontainer)<br>
Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute), [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), XmlRootAttribute

## Properties

### **timestampUTC**

```csharp
public DateTime timestampUTC { get; set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **message**

```csharp
public string message { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **stackTrace**

```csharp
public string stackTrace { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **source**

```csharp
public string source { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **exceptionContainer()**

```csharp
public exceptionContainer()
```

### **exceptionContainer(String)**

```csharp
public exceptionContainer(string message)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **exceptionContainer(Exception)**

```csharp
public exceptionContainer(Exception ex)
```

#### Parameters

`ex` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

## Methods

### **ToString()**

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **toException()**

```csharp
public Exception toException()
```

#### Returns

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

---

[`< Back`](./)
