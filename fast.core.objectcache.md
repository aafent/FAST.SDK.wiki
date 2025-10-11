[`< Back`](./)

---

# objectCache

Namespace: FAST.Core

Object Cache helper class

```csharp
public class objectCache
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [objectCache](./fast.core.objectcache)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **exists**

```csharp
public bool exists { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **expired**

```csharp
public bool expired { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **timeToLive**

```csharp
public TimeSpan timeToLive { get; set; }
```

#### Property Value

[TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>

## Constructors

### **objectCache(String)**

```csharp
public objectCache(string name)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **objectCache(String, String)**

```csharp
public objectCache(string name, string json)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`json` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **objectCache(String, Object)**

```csharp
public objectCache(string name, object objectToCache)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`objectToCache` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

## Methods

### **setObject(String)**

```csharp
public void setObject(string json)
```

#### Parameters

`json` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **setObject(Object)**

```csharp
public void setObject(object objectToCache)
```

#### Parameters

`objectToCache` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **keep()**

```csharp
public void keep()
```

### **forget()**

```csharp
public void forget()
```

### **read()**

```csharp
public string read()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **toObject&lt;T&gt;()**

```csharp
public T toObject<T>()
```

#### Type Parameters

`T`<br>

#### Returns

T<br>

---

[`< Back`](./)
