[`< Back`](./)

---

# stringsList

Namespace: FAST.Strings

```csharp
public class stringsList
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [stringsList](./fast.strings.stringslist)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Fields

### **defaultDelimiter**

```csharp
public string defaultDelimiter;
```

## Properties

### **eol**

```csharp
public bool eol { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **stringsList()**

```csharp
public stringsList()
```

### **stringsList(String)**

```csharp
public stringsList(string stringList)
```

#### Parameters

`stringList` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **stringsList(String, String)**

```csharp
public stringsList(string stringList, string delimiter)
```

#### Parameters

`stringList` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`delimiter` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **nextToken()**

```csharp
public string nextToken()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **nextToken(String)**

```csharp
public string nextToken(string delimiter)
```

#### Parameters

`delimiter` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **setStringList(String)**

```csharp
public void setStringList(string stringList)
```

#### Parameters

`stringList` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **reset()**

```csharp
public void reset()
```

### **add(String, String)**

```csharp
public string add(string stringToAddToList, string delimiter)
```

#### Parameters

`stringToAddToList` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`delimiter` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getStringList()**

```csharp
public string getStringList()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getRemainingStringList()**

```csharp
public string getRemainingStringList()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **join(String[], String)**

```csharp
public static string join(String[] tokenToJoin, string delimeter)
```

#### Parameters

`tokenToJoin` [String[]](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`delimeter` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **nextToken(String&, String)**

```csharp
public static string nextToken(String& stringList, string delimiter)
```

#### Parameters

`stringList` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`delimiter` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **token(String, String, Int32)**

```csharp
public static string token(string stringList, string delimiter, int numberOfToken)
```

#### Parameters

`stringList` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`delimiter` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`numberOfToken` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **containsInList(String, String, String)**

```csharp
public static bool containsInList(string stringList, string delimiter, string valueToCheck)
```

#### Parameters

`stringList` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`delimiter` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`valueToCheck` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **containsInList(String, String, String, String)**

```csharp
public static bool containsInList(string stringList, string delimiter, string allValuesSymbol, string valueToCheck)
```

#### Parameters

`stringList` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`delimiter` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`allValuesSymbol` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`valueToCheck` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

---

[`< Back`](./)
