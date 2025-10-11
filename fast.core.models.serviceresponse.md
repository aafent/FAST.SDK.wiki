[`< Back`](./)

---

# serviceResponse

Namespace: FAST.Core.Models

```csharp
public class serviceResponse : IserviceResponse, IerrorCarrier, IerrorQuestion, IdataFoundQuestion
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [serviceResponse](./fast.core.models.serviceresponse)<br>
Implements [IserviceResponse](./fast.core.models.iserviceresponse), [IerrorCarrier](./fast.core.models.ierrorcarrier), [IerrorQuestion](./fast.core.models.ierrorquestion), [IdataFoundQuestion](./fast.core.models.idatafoundquestion)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), DataContractAttribute

## Properties

### **errorText**

```csharp
public string errorText { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **extendedErrorText**

```csharp
public string extendedErrorText { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **hasError**

```csharp
public bool hasError { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **dataNotFound**

```csharp
public bool dataNotFound { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **tag**

```csharp
public string tag { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **serviceResponse()**

```csharp
public serviceResponse()
```

## Methods

### **copyFrom(IserviceResponse)**

```csharp
public void copyFrom(IserviceResponse source)
```

#### Parameters

`source` [IserviceResponse](./fast.core.models.iserviceresponse)<br>

### **copyFrom&lt;T&gt;(errorsContainer&lt;T&gt;)**

```csharp
public void copyFrom<T>(errorsContainer<T> source)
```

#### Type Parameters

`T`<br>

#### Parameters

`source` errorsContainer&lt;T&gt;<br>

### **setError(String)**

```csharp
public void setError(string errorText)
```

#### Parameters

`errorText` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **returnError&lt;T&gt;(String)**

```csharp
public T returnError<T>(string errorText)
```

#### Type Parameters

`T`<br>

#### Parameters

`errorText` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

T<br>

### **setUnderlyingError(IserviceResponse, String)**

```csharp
public static void setUnderlyingError(IserviceResponse response, string errorText)
```

#### Parameters

`response` [IserviceResponse](./fast.core.models.iserviceresponse)<br>

`errorText` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **success()**

```csharp
public static serviceResponse success()
```

#### Returns

[serviceResponse](./fast.core.models.serviceresponse)<br>

### **generalError(String)**

```csharp
public static serviceResponse generalError(string errorText)
```

#### Parameters

`errorText` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[serviceResponse](./fast.core.models.serviceresponse)<br>

### **exceptionToMultiError(Exception, ImultiErrorCarrier)**

```csharp
public static void exceptionToMultiError(Exception ex, ImultiErrorCarrier response)
```

#### Parameters

`ex` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`response` [ImultiErrorCarrier](./fast.core.models.imultierrorcarrier)<br>

### **exceptionToError(Exception, serviceResponse)**

```csharp
public static void exceptionToError(Exception ex, serviceResponse response)
```

#### Parameters

`ex` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`response` [serviceResponse](./fast.core.models.serviceresponse)<br>

---

[`< Back`](./)
