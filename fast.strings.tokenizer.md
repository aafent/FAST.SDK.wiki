[`< Back`](./)

---

# tokenizer

Namespace: FAST.Strings

```csharp
public class tokenizer
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [tokenizer](./fast.strings.tokenizer)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Fields

### **tokenDelimeters**

```csharp
public List<string> tokenDelimeters;
```

## Properties

### **results**

```csharp
public List<string> results { get; private set; }
```

#### Property Value

[List&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

## Constructors

### **tokenizer()**

```csharp
public tokenizer()
```

### **tokenizer(String)**

```csharp
public tokenizer(string expression)
```

#### Parameters

`expression` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **tokenizer(List&lt;String&gt;, String)**

```csharp
public tokenizer(List<string> tokens, string expression)
```

#### Parameters

`tokens` [List&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

`expression` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **setExpression(String)**

```csharp
public void setExpression(string expression)
```

#### Parameters

`expression` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **queueTokens(String, String, String, Char, Boolean)**

```csharp
public static Queue<tokenEntry> queueTokens(string input, string beginDelimeter, string endDelimeter, char escapeChar, bool removeEscapeCharacters)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`beginDelimeter` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`endDelimeter` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`escapeChar` [Char](https://docs.microsoft.com/en-us/dotnet/api/system.char)<br>

`removeEscapeCharacters` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[Queue&lt;tokenEntry&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.queue-1)<br>

### **removeEscapeCharacter(String, Char)**

```csharp
public static string removeEscapeCharacter(string input, char escapeChar)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`escapeChar` [Char](https://docs.microsoft.com/en-us/dotnet/api/system.char)<br>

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

### **findThenSubstring(String&, Boolean, String, String, String)**

```csharp
public static string findThenSubstring(String& input, bool modifyInput, string searchFor, string startToken, string endToken)
```

#### Parameters

`input` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`modifyInput` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`searchFor` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`startToken` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`endToken` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **splitTokenized(String, String)**

```csharp
public static IEnumerable<string> splitTokenized(string delimeter, string input)
```

#### Parameters

`delimeter` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IEnumerable&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **tokenizeLikeMacroCommands(String)**

```csharp
public static IEnumerable<string> tokenizeLikeMacroCommands(string input)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IEnumerable&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

---

[`< Back`](./)
