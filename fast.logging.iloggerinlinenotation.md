[`< Back`](./)

---

# IloggerInlineNotation

Namespace: FAST.Logging

Interface with commands inline notation for fastLogger static class

```csharp
public interface IloggerInlineNotation : IloggerInlineNotation2ndLevel, IloggerInlineNotation3ndLevel
```

Implements [IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel), [IloggerInlineNotation3ndLevel](./fast.logging.iloggerinlinenotation3ndlevel)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **debug(String, String)**

```csharp
IloggerInlineNotation2ndLevel debug(string message, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **error(Exception, String, String)**

```csharp
IloggerInlineNotation2ndLevel error(Exception carryingException, string source, string extra)
```

#### Parameters

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **error(String, String, String)**

```csharp
IloggerInlineNotation2ndLevel error(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **error(String, Exception, String, String)**

```csharp
IloggerInlineNotation2ndLevel error(string message, Exception carryingException, string source, string extra)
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
IloggerInlineNotation2ndLevel fatal(Exception carryingException, string source, string extra)
```

#### Parameters

`carryingException` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **fatal(String, String, String)**

```csharp
IloggerInlineNotation2ndLevel fatal(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **fatal(String, Exception, String, String)**

```csharp
IloggerInlineNotation2ndLevel fatal(string message, Exception carryingException, string source, string extra)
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
IloggerInlineNotation2ndLevel info(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **trace(String, String)**

```csharp
IloggerInlineNotation2ndLevel trace(string message, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **warning(String, String, String)**

```csharp
IloggerInlineNotation2ndLevel warning(string message, string source, string extra)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extra` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation2ndLevel](./fast.logging.iloggerinlinenotation2ndlevel)<br>

### **guid(String)**

```csharp
IloggerInlineNotation guid(string guidToUse)
```

#### Parameters

`guidToUse` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IloggerInlineNotation](./fast.logging.iloggerinlinenotation)<br>

### **getGuid()**

```csharp
string getGuid()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
