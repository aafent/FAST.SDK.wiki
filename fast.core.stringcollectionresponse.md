[`< Back`](./)

---

# stringCollectionResponse

Namespace: FAST.Core

A Service Response containing a List of strings field with name: data

```csharp
public class stringCollectionResponse : FAST.Core.Models.serviceResponse, FAST.Core.Models.IserviceResponse, FAST.Core.Models.IerrorCarrier, FAST.Core.Models.IerrorQuestion, FAST.Core.Models.IdataFoundQuestion
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [serviceResponse](./fast.core.models.serviceresponse) → [stringCollectionResponse](./fast.core.stringcollectionresponse)<br>
Implements [IserviceResponse](./fast.core.models.iserviceresponse), [IerrorCarrier](./fast.core.models.ierrorcarrier), [IerrorQuestion](./fast.core.models.ierrorquestion), [IdataFoundQuestion](./fast.core.models.idatafoundquestion)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), DataContractAttribute

## Properties

### **data**

The Collection (List) of strings

```csharp
public List<string> data { get; set; }
```

#### Property Value

[List&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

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

### **stringCollectionResponse()**

Constructor without arguments

```csharp
public stringCollectionResponse()
```

---

[`< Back`](./)
