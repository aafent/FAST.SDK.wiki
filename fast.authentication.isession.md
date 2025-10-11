[`< Back`](./)

---

# ISession

Namespace: FAST.Authentication

```csharp
public interface ISession
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Properties

### **id**

```csharp
public abstract string id { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **user**

```csharp
public abstract object user { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **loginTime**

```csharp
public abstract DateTime loginTime { get; set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

## Methods

### **getSessionID&lt;T&gt;()**

```csharp
ISessionID getSessionID<T>()
```

#### Type Parameters

`T`<br>

#### Returns

[ISessionID](./fast.authentication.isessionid)<br>

### **forget(IFastGlobals)**

```csharp
void forget(IFastGlobals globals)
```

#### Parameters

`globals` [IFastGlobals](./fast.core.ifastglobals)<br>

---

[`< Back`](./)
