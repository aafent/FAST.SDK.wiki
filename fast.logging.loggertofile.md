[`< Back`](./)

---

# loggerToFile

Namespace: FAST.Logging

Logger adapter, to log at a file.

```csharp
public class loggerToFile : IloggerAdapter
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [loggerToFile](./fast.logging.loggertofile)<br>
Implements [IloggerAdapter](./fast.logging.iloggeradapter)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **logFilePath**

Full path to the logfile. 
 If the logfile contains the character dash '-' at the file name part and the keepDaillyFiles is true,
 then the character - will be replaces by the current date of the format yyyyMMdd.

```csharp
public string logFilePath { get; private set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **keepDaillyFiles**

Enable to keep dailly files. See logFilePath property for more information.

```csharp
public bool keepDaillyFiles { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **loggerToFile()**

```csharp
public loggerToFile()
```

## Methods

### **bind(Ilogger)**

```csharp
public void bind(Ilogger logger)
```

#### Parameters

`logger` [Ilogger](./fast.logging.ilogger)<br>

### **init()**

```csharp
public void init()
```

### **write(levels, String, String, String, Exception, String)**

```csharp
public void write(levels level, string source, string message, string extra, Exception curringException, string formatedMessage)
```

#### Parameters

`level` [levels](./fast.logging.levels)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`curringException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`formatedMessage` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
