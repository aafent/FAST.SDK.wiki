[`< Back`](./)

---

# resultsTextLog

Namespace: FAST.Logging

```csharp
public class resultsTextLog
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [resultsTextLog](./fast.logging.resultstextlog)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **messages**

```csharp
public List<entry> messages { get; private set; }
```

#### Property Value

[List&lt;entry&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

### **hasMessages**

```csharp
public bool hasMessages { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **resultsTextLog()**

```csharp
public resultsTextLog()
```

## Methods

### **add(String)**

```csharp
public void add(string message)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **add(levels, String)**

```csharp
public void add(levels level, string message)
```

#### Parameters

`level` [levels](./fast.logging.levels)<br>

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **clear()**

```csharp
public void clear()
```

### **tryTo(whatToTry, String, String)**

```csharp
public void tryTo(whatToTry codeToTry, string messageOnSuccess, string messageOnError)
```

#### Parameters

`codeToTry` [whatToTry](./fast.logging.resultstextlog.whattotry)<br>

`messageOnSuccess` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`messageOnError` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **empty()**

```csharp
public static resultsTextLog empty()
```

#### Returns

[resultsTextLog](./fast.logging.resultstextlog)<br>

---

[`< Back`](./)
