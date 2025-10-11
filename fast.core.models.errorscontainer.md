[`< Back`](./)

---

# errorsContainer

Namespace: FAST.Core.Models

```csharp
public class errorsContainer : errorsContainer`1
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [errorsContainer&lt;errorItem&gt;](./fast.core.models.errorscontainer-1) → [errorsContainer](./fast.core.models.errorscontainer)<br>
Attributes [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [DefaultMemberAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.defaultmemberattribute)

## Fields

### **items**

```csharp
public List<errorItem> items;
```

## Properties

### **Item**

```csharp
public errorItem Item { get; set; }
```

#### Property Value

[errorItem](./fast.core.models.erroritem)<br>

### **hasError**

```csharp
public bool hasError { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **hasWarning**

```csharp
public bool hasWarning { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **hasInformation**

```csharp
public bool hasInformation { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **success**

```csharp
public bool success { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **sucessWithoutWarnings**

```csharp
public bool sucessWithoutWarnings { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **fail**

```csharp
public bool fail { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **failOrWarnings**

```csharp
public bool failOrWarnings { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **errorsContainer()**

```csharp
public errorsContainer()
```

---

[`< Back`](./)
