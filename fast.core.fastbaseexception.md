[`< Back`](./)

---

# fastBaseException

Namespace: FAST.Core

fastBaseException is the base exception class for the FAST libraries.
 All library exceptions are derived from this.

```csharp
public class fastBaseException : System.ApplicationException, System.Runtime.Serialization.ISerializable
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → [ApplicationException](https://docs.microsoft.com/en-us/dotnet/api/system.applicationexception) → [fastBaseException](./fast.core.fastbaseexception)<br>
Implements [ISerializable](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.iserializable)<br>
Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute), [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

**Remarks:**

NOTE: Not all exceptions thrown will be derived from this class.
 A variety of other exceptions are possible for example [ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)

## Properties

### **TargetSite**

```csharp
public MethodBase TargetSite { get; }
```

#### Property Value

[MethodBase](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodbase)<br>

### **Message**

```csharp
public string Message { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Data**

```csharp
public IDictionary Data { get; }
```

#### Property Value

[IDictionary](https://docs.microsoft.com/en-us/dotnet/api/system.collections.idictionary)<br>

### **InnerException**

```csharp
public Exception InnerException { get; }
```

#### Property Value

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

### **HelpLink**

```csharp
public string HelpLink { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Source**

```csharp
public string Source { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **HResult**

```csharp
public int HResult { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **StackTrace**

```csharp
public string StackTrace { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **fastBaseException()**

Initializes a new instance of the fastBaseException class.

```csharp
public fastBaseException()
```

### **fastBaseException(String)**

Initializes a new instance of the fastBaseException class with a specified error message.

```csharp
public fastBaseException(string message)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A message describing the exception.

### **fastBaseException(String, Exception)**

Initializes a new instance of the fastBaseException class with a specified
 error message and a reference to the inner exception that is the cause of this exception.

```csharp
public fastBaseException(string message, Exception innerException)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A message describing the exception.

`innerException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>
The inner exception

### **fastBaseException(String, IerrorCarrier)**

Initializes a new instance of the fastBaseException class with a specified

```csharp
public fastBaseException(string message, IerrorCarrier errors)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`errors` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>

### **fastBaseException(IerrorCarrier)**

Initializes a new instance of the fastBaseException class with a specified

```csharp
public fastBaseException(IerrorCarrier errors)
```

#### Parameters

`errors` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>

---

[`< Back`](./)
