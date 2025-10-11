[`< Back`](./)

---

# sessionID

Namespace: FAST.Authentication

```csharp
public class sessionID : ISessionID
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [sessionID](./fast.authentication.sessionid)<br>
Implements [ISessionID](./fast.authentication.isessionid)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **id**

```csharp
public string id { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **sessionID()**

```csharp
public sessionID()
```

### **sessionID(String)**

```csharp
public sessionID(string id)
```

#### Parameters

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **hasSession(IFastGlobals)**

```csharp
public bool hasSession(IFastGlobals globals)
```

#### Parameters

`globals` [IFastGlobals](./fast.core.ifastglobals)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **getSession(IFastGlobals)**

```csharp
public ISession getSession(IFastGlobals globals)
```

#### Parameters

`globals` [IFastGlobals](./fast.core.ifastglobals)<br>

#### Returns

[ISession](./fast.authentication.isession)<br>

---

[`< Back`](./)
