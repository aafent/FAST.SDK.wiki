[`< Back`](./)

---

# loggerInLineNotation

Namespace: FAST.Logging

Interface with commands inline notation for fastLogger static class

```csharp
public class loggerInLineNotation : IloggerInlineNotation, IloggerInlineNotation2ndLevel, IloggerInlineNotation3ndLevel
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [loggerInLineNotation](./fast.logging.loggerinlinenotation)<br>
Implements [IloggerInlineNotation](./fast.logging.iloggerinlinenotation), [IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel), [IloggerInlineNotation3ndLevel](./fast.logging.iloggerinlinenotation3ndlevel)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Constructors

### **loggerInLineNotation(Ilogger)**

```csharp
public loggerInLineNotation(Ilogger log)
```

#### Parameters

`log` [Ilogger](./fast.logging.ilogger)<br>

## Methods

### **debug(String, String)**

```csharp
public IloggerInlineNotation2ndLevel debug(string message, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **error(Exception, String, String)**

```csharp
public IloggerInlineNotation2ndLevel error(Exception carryingException, string source, string extra)
```

#### Parameters

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **error(String, String, String)**

```csharp
public IloggerInlineNotation2ndLevel error(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **error(String, Exception, String, String)**

```csharp
public IloggerInlineNotation2ndLevel error(string message, Exception carryingException, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **fatal(Exception, String, String)**

```csharp
public IloggerInlineNotation2ndLevel fatal(Exception carryingException, string source, string extra)
```

#### Parameters

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **fatal(String, String, String)**

```csharp
public IloggerInlineNotation2ndLevel fatal(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **fatal(String, Exception, String, String)**

```csharp
public IloggerInlineNotation2ndLevel fatal(string message, Exception carryingException, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **info(String, String, String)**

```csharp
public IloggerInlineNotation2ndLevel info(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **trace(String, String)**

```csharp
public IloggerInlineNotation2ndLevel trace(string message, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **warning(String, String, String)**

```csharp
public IloggerInlineNotation2ndLevel warning(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **throwException()**

Throw exception with the last logged message;

```csharp
public void throwException()
```

### **ToString()**

ToString() override

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string with the message

### **error()**

Log error with previous defined messages

```csharp
public IloggerInlineNotation2ndLevel error()
```

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **fatal()**

Log fatal error with previous defined messages

```csharp
public IloggerInlineNotation2ndLevel fatal()
```

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **warning()**

Log warning with previous defined messages

```csharp
public IloggerInlineNotation2ndLevel warning()
```

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **source(String)**

Set the source property of the log entry

```csharp
public IloggerInlineNotation2ndLevel source(string source)
```

#### Parameters

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The value for the source property

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **message(String)**

Set the message property of the log entry

```csharp
public IloggerInlineNotation2ndLevel message(string message)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The value for the message property

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **extra(String)**

Set the extra property of the log entry

```csharp
public IloggerInlineNotation2ndLevel extra(string extra)
```

#### Parameters

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The value for the extra property

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **guid(String)**

Set or Create a message Guid

```csharp
public IloggerInlineNotation guid(string guidToUse)
```

#### Parameters

`guidToUse` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Optional, The Guid to use, if omitted a new Guid will created

#### Returns

[IloggerInlineNotation](./fast.logging.iloggerinlinenotation)<br>

### **getGuid()**

Get or Create and Get a Guid for current message;

```csharp
public string getGuid()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Guid as a string

### **reset()**

Reset the inner values for the log entry. 
 The static fastLogger methods are calling this reset before any logging method.

```csharp
public void reset()
```

---

[`< Back`](./)
