[`< Back`](./)

---

# resultStatus

Namespace: FAST.Core

A class for the result status of a response

```csharp
public class resultStatus : IResultStatus
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [resultStatus](./fast.core.resultstatus)<br>
Implements [IResultStatus](./fast.core.iresultstatus)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **success**

if true, the execution was successful

```csharp
public bool success { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **message**

A result message (can also be an error message)

```csharp
public string message { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **data**

The data element of the result

```csharp
public object data { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **isSucceed**

true if the execution is succeed

```csharp
public bool isSucceed { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isFailed**

True if the execution is not succeed

```csharp
public bool isFailed { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **resultStatus()**

Constructor without arguments

```csharp
public resultStatus()
```

### **resultStatus(Exception)**

Constructor with an exception as argument
 The status will marked as Faild, the message will contain the error text of the exception

```csharp
public resultStatus(Exception ex)
```

#### Parameters

`ex` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>
The exception

## Methods

### **error(String)**

Return an instance to a faild result status.

```csharp
public static resultStatus error(string message)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Optional, an error message

#### Returns

[resultStatus](./fast.core.resultstatus)<br>
resultStatus, unsuccessfull (faild) status

### **succeed()**

Return an instance to a succeded result status.

```csharp
public static resultStatus succeed()
```

#### Returns

[resultStatus](./fast.core.resultstatus)<br>

---

[`< Back`](./)
