[`< Back`](./)

---

# IloggerAdapter

Namespace: FAST.Logging

Interface to implement a logger slot for the FAST logger

```csharp
public interface IloggerAdapter
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **write(levels, String, String, String, Exception, String)**

```csharp
void write(levels level, string source, string message, string extra, Exception curringException, string formatedMessage)
```

#### Parameters

`level` [levels](./fast.logging.levels)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`curringException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`formatedMessage` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **init()**

```csharp
void init()
```

### **bind(Ilogger)**

```csharp
void bind(Ilogger logger)
```

#### Parameters

`logger` [Ilogger](./fast.logging.ilogger)<br>

---

[`< Back`](./)
