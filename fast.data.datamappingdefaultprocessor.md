[`< Back`](./)

---

# dataMappingDefaultProcessor

Namespace: FAST.Data

Data Mapping - Default Processor, 
 supports only build-ins and add-ons.

```csharp
public class dataMappingDefaultProcessor : dataMappingProcessorAbstract
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [dataMappingProcessorAbstract](./fast.data.datamappingprocessorabstract) → [dataMappingDefaultProcessor](./fast.data.datamappingdefaultprocessor)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Constructors

### **dataMappingDefaultProcessor()**

```csharp
public dataMappingDefaultProcessor()
```

## Methods

### **tryMapping(Boolean, String, Object, Object&)**

```csharp
public bool tryMapping(bool isIncoming, string identifier, object input, Object& value)
```

#### Parameters

`isIncoming` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`identifier` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`input` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

`value` [Object&](https://docs.microsoft.com/en-us/dotnet/api/system.object&)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **tryMapping(Boolean, String, String, Object, Object&)**

```csharp
public bool tryMapping(bool isIncoming, string identifier, string args, object input, Object& value)
```

#### Parameters

`isIncoming` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`identifier` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`args` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`input` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

`value` [Object&](https://docs.microsoft.com/en-us/dotnet/api/system.object&)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

---

[`< Back`](./)
