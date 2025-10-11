[`< Back`](./)

---

# IUser

Namespace: FAST.Authentication

```csharp
public interface IUser
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Properties

### **id**

```csharp
public abstract string id { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **hasActiveSession**

```csharp
public abstract bool hasActiveSession { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **activeSession**

```csharp
public abstract ISession activeSession { get; }
```

#### Property Value

[ISession](./fast.authentication.isession)<br>

---

[`< Back`](./)
