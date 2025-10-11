[`< Back`](./)

---

# fastLogger

Namespace: FAST.Logging

Static FAST Logger

```csharp
public static class fastLogger
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [fastLogger](./fast.logging.fastlogger)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **log**

Inner logger, initially is the default and can change using the bindLogger() method.

```csharp
public static Ilogger log { get; }
```

#### Property Value

[Ilogger](./fast.logging.ilogger)<br>

### **L**

Static Property giving access to the Logger Commands without logging method (error,fatal,info etc)

```csharp
public static loggerInLineNotation L { get; }
```

#### Property Value

[loggerInLineNotation](./fast.logging.loggerinlinenotation)<br>

## Methods

### **bindLogger(Ilogger)**

Bind a new logger with the static fast logger (initially the default).

```csharp
public static Ilogger bindLogger(Ilogger logger)
```

#### Parameters

`logger` [Ilogger](./fast.logging.ilogger)<br>

#### Returns

[Ilogger](./fast.logging.ilogger)<br>
Ilogger, previous binder logger

### **debug(String, String)**

```csharp
public static loggerInLineNotation debug(string message, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[loggerInLineNotation](./fast.logging.loggerinlinenotation)<br>

### **error(Exception, String, String)**

```csharp
public static loggerInLineNotation error(Exception carryingException, string source, string extra)
```

#### Parameters

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[loggerInLineNotation](./fast.logging.loggerinlinenotation)<br>

### **error(IerrorCarrier, String, String)**

```csharp
public static loggerInLineNotation error(IerrorCarrier objectWithError, string source, string extra)
```

#### Parameters

`objectWithError` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[loggerInLineNotation](./fast.logging.loggerinlinenotation)<br>

### **error(String, String, String)**

```csharp
public static loggerInLineNotation error(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[loggerInLineNotation](./fast.logging.loggerinlinenotation)<br>

### **error(String, Exception, String, String)**

```csharp
public static loggerInLineNotation error(string message, Exception carryingException, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[loggerInLineNotation](./fast.logging.loggerinlinenotation)<br>

### **fatal(Exception, String, String)**

```csharp
public static loggerInLineNotation fatal(Exception carryingException, string source, string extra)
```

#### Parameters

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[loggerInLineNotation](./fast.logging.loggerinlinenotation)<br>

### **fatal(String, String, String)**

```csharp
public static loggerInLineNotation fatal(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[loggerInLineNotation](./fast.logging.loggerinlinenotation)<br>

### **fatal(String, Exception, String, String)**

```csharp
public static loggerInLineNotation fatal(string message, Exception carryingException, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[loggerInLineNotation](./fast.logging.loggerinlinenotation)<br>

### **info(String, String, String)**

```csharp
public static loggerInLineNotation info(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[loggerInLineNotation](./fast.logging.loggerinlinenotation)<br>

### **trace(String, String)**

```csharp
public static loggerInLineNotation trace(string message, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[loggerInLineNotation](./fast.logging.loggerinlinenotation)<br>

### **warning(String, String, String)**

```csharp
public static loggerInLineNotation warning(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[loggerInLineNotation](./fast.logging.loggerinlinenotation)<br>

---

[`< Back`](./)
