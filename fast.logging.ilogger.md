[`< Back`](./)

---

# Ilogger

Namespace: FAST.Logging

```csharp
public interface Ilogger
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **debug(String, String)**

```csharp
void debug(string message, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **error(Exception, String, String)**

```csharp
void error(Exception carryingException, string source, string extra)
```

#### Parameters

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **error(String, String, String)**

```csharp
void error(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **error(String, Exception, String, String)**

```csharp
void error(string message, Exception carryingException, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **fatal(Exception, String, String)**

```csharp
void fatal(Exception carryingException, string source, string extra)
```

#### Parameters

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **fatal(String, String, String)**

```csharp
void fatal(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **fatal(String, Exception, String, String)**

```csharp
void fatal(string message, Exception carryingException, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **info(String, String, String)**

```csharp
void info(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **trace(String, String)**

```csharp
void trace(string message, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **warning(String, String, String)**

```csharp
void warning(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
