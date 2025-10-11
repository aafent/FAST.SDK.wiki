[`< Back`](./)

---

# emptyObject

Namespace: FAST.Core

An empty object to represent null or empty values in a type-safe way.

```csharp
public class emptyObject : IemptyObject
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [emptyObject](./fast.core.emptyobject)<br>
Implements [IemptyObject](./fast.core.iemptyobject)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Constructors

### **emptyObject()**

```csharp
public emptyObject()
```

## Methods

### **instance()**

Creates a new instance of an empty object.

```csharp
public static IemptyObject instance()
```

#### Returns

[IemptyObject](./fast.core.iemptyobject)<br>

### **itIs(Object)**

Return if an object is an empty object.

```csharp
public static bool itIs(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isNullOrEmpty(Object)**

Return if an object is null or an empty object.

```csharp
public static bool isNullOrEmpty(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **toNullIfEmpty(Object)**

Return null if the object is null or an empty object, otherwise return the object.

```csharp
public static object toNullIfEmpty(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **toEmptyIfNull(Object)**

Return an empty object if the object is null, otherwise return the object.

```csharp
public static object toEmptyIfNull(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

---

[`< Back`](./)
