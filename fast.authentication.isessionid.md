[`< Back`](./)

---

# ISessionID

Namespace: FAST.Authentication

```csharp
public interface ISessionID
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Properties

### **id**

```csharp
public abstract string id { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **hasSession(IFastGlobals)**

```csharp
bool hasSession(IFastGlobals globals)
```

#### Parameters

`globals` [IFastGlobals](./fast.core.ifastglobals)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **getSession(IFastGlobals)**

```csharp
ISession getSession(IFastGlobals globals)
```

#### Parameters

`globals` [IFastGlobals](./fast.core.ifastglobals)<br>

#### Returns

[ISession](./fast.authentication.isession)<br>

---

[`< Back`](./)
