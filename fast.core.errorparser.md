[`< Back`](./)

---

# errorParser

Namespace: FAST.Core

Error parser and helper for errors and exceptions

```csharp
public class errorParser
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [errorParser](./fast.core.errorparser)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Fields

### **traceSeparator**

The trace separator

```csharp
public string traceSeparator;
```

### **messageSeparator**

The messages separator

```csharp
public string messageSeparator;
```

### **errors**

A collection with the errors

```csharp
public List<string> errors;
```

### **levels**

The number of levels of the underlying error

```csharp
public int levels;
```

## Properties

### **singleError**

The underlying error container, as single Error container

```csharp
public IerrorCarrier singleError { get; set; }
```

#### Property Value

[IerrorCarrier](./fast.core.models.ierrorcarrier)<br>

### **multiError**

The underlying error container, as multi Error container

```csharp
public ImultiErrorCarrier multiError { get; set; }
```

#### Property Value

[ImultiErrorCarrier](./fast.core.models.imultierrorcarrier)<br>

### **message**

The error message

```csharp
public string message { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **source**

The source of the error

```csharp
public string source { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **stackTrace**

The stack trace to the error

```csharp
public string stackTrace { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **traceSeperator**

#### Caution

Use traceSeparator instead

---

```csharp
public string traceSeperator { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **messageSeperator**

#### Caution

Use messageSeparator instead

---

```csharp
public string messageSeperator { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **errorParser()**

No arguments constructor, used to construct an error from scratch

```csharp
public errorParser()
```

### **errorParser(Exception)**

Constructor with exception as argument

```csharp
public errorParser(Exception ex)
```

#### Parameters

`ex` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

### **errorParser(String)**

Constructor with a string message with the error text

```csharp
public errorParser(string message)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **errorParser(IerrorCarrier)**

Constructor with an single error carrier as argument

```csharp
public errorParser(IerrorCarrier source)
```

#### Parameters

`source` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>

### **errorParser(ImultiErrorCarrier)**

Constructor with a multi error carrier as argument

```csharp
public errorParser(ImultiErrorCarrier source)
```

#### Parameters

`source` [ImultiErrorCarrier](./fast.core.models.imultierrorcarrier)<br>

## Methods

### **add(Exception)**

Add an exception to the underlying errors

```csharp
public errorParser add(Exception ex)
```

#### Parameters

`ex` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>
The exception to add

#### Returns

[errorParser](./fast.core.errorparser)<br>
Self

### **add(String)**

Add an error message to the underlying errors

```csharp
public errorParser add(string message)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The message to add

#### Returns

[errorParser](./fast.core.errorparser)<br>
Self

### **add(IerrorCarrier)**

Add multi error carrier to the underlying errors

```csharp
public errorParser add(IerrorCarrier source)
```

#### Parameters

`source` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>

#### Returns

[errorParser](./fast.core.errorparser)<br>
Self

### **add(ImultiErrorCarrier)**

Add single error carrier to the underlying errors

```csharp
public errorParser add(ImultiErrorCarrier source)
```

#### Parameters

`source` [ImultiErrorCarrier](./fast.core.models.imultierrorcarrier)<br>

#### Returns

[errorParser](./fast.core.errorparser)<br>

### **logError(Boolean)**

Log the error using the fast logger

```csharp
public errorParser logError(bool isFatal)
```

#### Parameters

`isFatal` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[errorParser](./fast.core.errorparser)<br>
Self

### **logWarning()**

Log the error as warning using the fast logger

```csharp
public errorParser logWarning()
```

#### Returns

[errorParser](./fast.core.errorparser)<br>
Self

### **ToString()**

Convert to a single error message

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **hasError(IerrorCarrier)**

Check if there is an error in an single error carrier

```csharp
public static bool hasError(IerrorCarrier errorCarrier)
```

#### Parameters

`errorCarrier` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>
The error carrier

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Boolean, true if has errors

### **copyTo(IerrorCarrier)**

Copy underlying errors to another error carrier destinations

```csharp
public void copyTo(IerrorCarrier destination)
```

#### Parameters

`destination` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>
The destination

### **copyTo(ImultiErrorCarrier)**

Copy underlying errors to another multi error carrier destination

```csharp
public void copyTo(ImultiErrorCarrier destination)
```

#### Parameters

`destination` [ImultiErrorCarrier](./fast.core.models.imultierrorcarrier)<br>
The destination

### **copy(IerrorCarrier, IerrorCarrier)**

Copy errors from a source to a destination

```csharp
public static void copy(IerrorCarrier source, IerrorCarrier destination)
```

#### Parameters

`source` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>
The source

`destination` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>
the destination

### **copy(ImultiErrorCarrier, ImultiErrorCarrier)**

Copy errors from a source to a destination

```csharp
public static void copy(ImultiErrorCarrier source, ImultiErrorCarrier destination)
```

#### Parameters

`source` [ImultiErrorCarrier](./fast.core.models.imultierrorcarrier)<br>
The source

`destination` [ImultiErrorCarrier](./fast.core.models.imultierrorcarrier)<br>
the destination

### **copy(IerrorCarrier, ImultiErrorCarrier)**

Copy errors from a source to a destination

```csharp
public static void copy(IerrorCarrier source, ImultiErrorCarrier destination)
```

#### Parameters

`source` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>
The source

`destination` [ImultiErrorCarrier](./fast.core.models.imultierrorcarrier)<br>
the destination

### **copy(ImultiErrorCarrier, IerrorCarrier)**

Copy errors from a source to a destination

```csharp
public static void copy(ImultiErrorCarrier source, IerrorCarrier destination)
```

#### Parameters

`source` [ImultiErrorCarrier](./fast.core.models.imultierrorcarrier)<br>
The source

`destination` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>
the destination

### **copy(IerrorExtractor, IerrorCarrier)**

Copy errors from a source to a destination

```csharp
public static void copy(IerrorExtractor source, IerrorCarrier destination)
```

#### Parameters

`source` [IerrorExtractor](./fast.core.models.ierrorextractor)<br>
The source

`destination` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>
the destination

### **getMostInner(Exception)**

Gets the most inner (deepest) exception of a given Exception object

```csharp
public static Exception getMostInner(Exception ex)
```

#### Parameters

`ex` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>
Source Exception

#### Returns

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

### **error(IerrorCarrier)**

Return Exception from IerrorCarrier

```csharp
public static Exception error(IerrorCarrier source)
```

#### Parameters

`source` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>

#### Returns

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>
The new exception. eg: throw errorParser.error(result);

### **error(ImultiErrorCarrier)**

Return Exception from ImultiErrorCarrier

```csharp
public static Exception error(ImultiErrorCarrier source)
```

#### Parameters

`source` [ImultiErrorCarrier](./fast.core.models.imultierrorcarrier)<br>

#### Returns

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>
The new exception. eg: throw errorParser.error(result);

### **errorTo(String, IerrorCarrier)**

Place error to the destination instance

```csharp
public static void errorTo(string message, IerrorCarrier destination)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
the message to add

`destination` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>
the destination instance

### **errorTo(Exception, IerrorCarrier)**

Place error to the destination instance

```csharp
public static void errorTo(Exception ex, IerrorCarrier destination)
```

#### Parameters

`ex` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`destination` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>
the destination instance

### **errorAddTo(Exception, ImultiErrorCarrier)**

Add error to a multi error carrier destination

```csharp
public static void errorAddTo(Exception ex, ImultiErrorCarrier destination)
```

#### Parameters

`ex` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

`destination` [ImultiErrorCarrier](./fast.core.models.imultierrorcarrier)<br>
the destination instance

### **errorAddTo(String, ImultiErrorCarrier)**

Add error to a multi error carrier destination

```csharp
public static void errorAddTo(string message, ImultiErrorCarrier destination)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
the message text

`destination` [ImultiErrorCarrier](./fast.core.models.imultierrorcarrier)<br>
the destination

---

[`< Back`](./)
