[`< Back`](./)

---

# timeStampSpan

Namespace: FAST.Files

```csharp
public class timeStampSpan
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [timeStampSpan](./fast.files.timestampspan)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **stamp**

```csharp
public string stamp { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **isValid**

```csharp
public bool isValid { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isInvalid**

```csharp
public bool isInvalid { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **hasSequencePart**

```csharp
public bool hasSequencePart { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **sequencePart**

```csharp
public string sequencePart { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **dateTimeStamp**

```csharp
public string dateTimeStamp { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **datePart**

```csharp
public string datePart { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **timePart**

```csharp
public string timePart { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **timeStampSpan(String)**

```csharp
public timeStampSpan(string timeStamp)
```

#### Parameters

`timeStamp` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **Equals(Object)**

```csharp
public bool Equals(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **GetHashCode()**

```csharp
public int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **toDateTime()**

```csharp
public DateTime toDateTime()
```

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **ToString()**

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **timeStampFromFilePath(String)**

```csharp
public static string timeStampFromFilePath(string fullPath)
```

#### Parameters

`fullPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **timeStampSpanFromFilePath(String)**

```csharp
public static timeStampSpan timeStampSpanFromFilePath(string fullPath)
```

#### Parameters

`fullPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[timeStampSpan](./fast.files.timestampspan)<br>

### **newTimeStampSpan()**

```csharp
public static timeStampSpan newTimeStampSpan()
```

#### Returns

[timeStampSpan](./fast.files.timestampspan)<br>

### **timeStampSpanFromYMD(String)**

```csharp
public static timeStampSpan timeStampSpanFromYMD(string YMD)
```

#### Parameters

`YMD` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[timeStampSpan](./fast.files.timestampspan)<br>

---

[`< Back`](./)
