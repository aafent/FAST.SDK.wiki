[`< Back`](./)

---

# stringsHelperRegex

Namespace: FAST.Strings

helper with string functions using RegEx engine

```csharp
public static class stringsHelperRegex
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [stringsHelperRegex](./fast.strings.stringshelperregex)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **countOccurrences(String, String)**

Count number of occurrences in string

```csharp
public static int countOccurrences(string value, string stringToMatch)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`stringToMatch` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string or pattern find

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **split(String, String)**

An implemetation of string split using regex expresion

```csharp
public static String[] split(string expression, string input)
```

#### Parameters

`expression` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String[]](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string array

### **isMatching(String, String)**

Validate any matching patter
 regexValues static class contains many out of the box patters
 eg: matchingIP4Address, matchingEMail etc

```csharp
public static bool isMatching(string value, string pattern)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string value

`pattern` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true or false if matching the pattern if valid

### **removeLineFeeds(String)**

Replace Line Feeds

```csharp
public static string removeLineFeeds(string value)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string to remove line feeds

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
System.string

---

[`< Back`](./)
