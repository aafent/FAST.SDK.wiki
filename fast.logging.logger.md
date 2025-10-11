[`< Back`](./)

---

# logger

Namespace: FAST.Logging

defaultMessageFormat: is "{l} {d}: {s}\t:{m}" 
 {d} is the date, defaultDatestampFormat is "dd/MM/yyyy HH:mm:ss.fff"
 {s} is the source
 {m} is the message text
 {e} is the extra text
 {l} is the severity level

```csharp
public class logger : Ilogger
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [logger](./fast.logging.logger)<br>
Implements [Ilogger](./fast.logging.ilogger)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **config**

```csharp
public loggerConfiguration config { get; set; }
```

#### Property Value

[loggerConfiguration](./fast.logging.loggerconfiguration)<br>

### **isConfigurationLocked**

```csharp
public bool isConfigurationLocked { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **logger()**

Constructor without parameters

```csharp
public logger()
```

### **logger(loggerEngines)**

Constructor with one logging engine pre-routed

```csharp
public logger(loggerEngines logEngine)
```

#### Parameters

`logEngine` [loggerEngines](./fast.logging.loggerengines)<br>
The logging engine

### **logger(loggerEngines[])**

Constructor with more than one logging engine pre-routed

```csharp
public logger(loggerEngines[] logEngines)
```

#### Parameters

`logEngines` [loggerEngines[]](./fast.logging.loggerengines)<br>

## Methods

### **lockConfiguration()**

Do not permit further logging configuration changes

```csharp
public void lockConfiguration()
```

### **write(levels, String, String, String, Exception)**

Raw write logging details

```csharp
public void write(levels level, string source, string message, string extra, Exception carryingException)
```

#### Parameters

`level` [levels](./fast.logging.levels)<br>
The level

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The source

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Empty string (exception must provided) or the message that will be combined with an exception (if will provided)

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Extra information

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>
null (message must provided) or/and an exception

### **debug(String, String)**

```csharp
public void debug(string message, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **trace(String, String)**

```csharp
public void trace(string message, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **info(String, String, String)**

```csharp
public void info(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **warning(String, String, String)**

```csharp
public void warning(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **error(String, String, String)**

```csharp
public void error(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **error(String, Exception, String, String)**

```csharp
public void error(string message, Exception carryingException, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **error(Exception, String, String)**

```csharp
public void error(Exception carryingException, string source, string extra)
```

#### Parameters

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **fatal(String, String, String)**

```csharp
public void fatal(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **fatal(String, Exception, String, String)**

```csharp
public void fatal(string message, Exception carryingException, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **fatal(Exception, String, String)**

```csharp
public void fatal(Exception carryingException, string source, string extra)
```

#### Parameters

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
