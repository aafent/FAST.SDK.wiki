[`< Back`](./)

---

# rowsResponse&lt;T&gt;

Namespace: FAST.Core.Models

```csharp
public class rowsResponse<T> : serviceResponse, IserviceResponse, IerrorCarrier, IerrorQuestion, IdataFoundQuestion, Irowset`1, IcommonInRowData
```

#### Type Parameters

`T`<br>

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [serviceResponse](./fast.core.models.serviceresponse) → [rowsResponse&lt;T&gt;](./fast.core.models.rowsresponse-1)<br>
Implements [IserviceResponse](./fast.core.models.iserviceresponse), [IerrorCarrier](./fast.core.models.ierrorcarrier), [IerrorQuestion](./fast.core.models.ierrorquestion), [IdataFoundQuestion](./fast.core.models.idatafoundquestion), Irowset&lt;T&gt;, [IcommonInRowData](./fast.core.models.icommoninrowdata)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), DataContractAttribute

## Properties

### **data**

```csharp
public List<T> data { get; set; }
```

#### Property Value

List&lt;T&gt;<br>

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

### **rowsResponse()**

```csharp
public rowsResponse()
```

---

[`< Back`](./)
