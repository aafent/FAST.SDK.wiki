[`< Back`](./)

---

# errorsContainer&lt;T&gt;

Namespace: FAST.Core.Models

```csharp
public class errorsContainer<T>
```

#### Type Parameters

`T`<br>

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [errorsContainer&lt;T&gt;](./fast.core.models.errorscontainer-1)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [DefaultMemberAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.defaultmemberattribute)

## Fields

### **items**

```csharp
public List<T> items;
```

## Properties

### **Item**

```csharp
public T Item { get; set; }
```

#### Property Value

T<br>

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

## Methods

### **add(T)**

```csharp
public void add(T item)
```

#### Parameters

`item` T<br>

### **add(errorTypes, String)**

```csharp
public void add(errorTypes type, string description)
```

#### Parameters

`type` [errorTypes](./fast.core.models.errortypes)<br>

`description` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **clear()**

```csharp
public void clear()
```

### **copyItemTo(T, T)**

```csharp
public void copyItemTo(T source, T destination)
```

#### Parameters

`source` T<br>

`destination` T<br>

### **copyTo(errorsContainer&lt;T&gt;)**

```csharp
public errorsContainer<T> copyTo(errorsContainer<T> destination)
```

#### Parameters

`destination` [errorsContainer&lt;T&gt;](./fast.core.models.errorscontainer-1)<br>

#### Returns

[errorsContainer&lt;T&gt;](./fast.core.models.errorscontainer-1)<br>

---

[`< Back`](./)
