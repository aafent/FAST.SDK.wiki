[`< Back`](./)

---

# rowResponse&lt;T&gt;

Namespace: FAST.Core.Models

```csharp
public class rowResponse<T> : serviceResponse, IserviceResponse, IerrorCarrier, IerrorQuestion, IdataFoundQuestion, IRow`1, IcommonInRowData
```

#### Type Parameters

`T`<br>

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [serviceResponse](./fast.core.models.serviceresponse) → [rowResponse&lt;T&gt;](./fast.core.models.rowresponse-1)<br>
Implements [IserviceResponse](./fast.core.models.iserviceresponse), [IerrorCarrier](./fast.core.models.ierrorcarrier), [IerrorQuestion](./fast.core.models.ierrorquestion), [IdataFoundQuestion](./fast.core.models.idatafoundquestion), IRow&lt;T&gt;, [IcommonInRowData](./fast.core.models.icommoninrowdata)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), DataContractAttribute

## Properties

### **data**

```csharp
public T data { get; set; }
```

#### Property Value

T<br>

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

### **rowResponse()**

```csharp
public rowResponse()
```

---

[`< Back`](./)
