[`< Back`](./)

---

# stringResponse

Namespace: FAST.Core

A Service Response containing a result a string value

```csharp
public class stringResponse : FAST.Core.Models.rowResponse`1[[System.String, System.Private.CoreLib, Version=8.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], FAST.Core.Models.IserviceResponse, FAST.Core.Models.IerrorCarrier, FAST.Core.Models.IerrorQuestion, FAST.Core.Models.IdataFoundQuestion, FAST.Core.Models.IRow`1[[System.String, System.Private.CoreLib, Version=8.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], FAST.Core.Models.IcommonInRowData
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [serviceResponse](./fast.core.models.serviceresponse) → [rowResponse&lt;String&gt;](./fast.core.models.rowresponse-1) → [stringResponse](./fast.core.stringresponse)<br>
Implements [IserviceResponse](./fast.core.models.iserviceresponse), [IerrorCarrier](./fast.core.models.ierrorcarrier), [IerrorQuestion](./fast.core.models.ierrorquestion), [IdataFoundQuestion](./fast.core.models.idatafoundquestion), [IRow&lt;String&gt;](./fast.core.models.irow-1), [IcommonInRowData](./fast.core.models.icommoninrowdata)<br>
Attributes [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), DataContractAttribute

## Properties

### **data**

```csharp
public string data { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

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

### **stringResponse()**

Constructor without arguments

```csharp
public stringResponse()
```

---

[`< Back`](./)
