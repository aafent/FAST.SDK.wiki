[`< Back`](./)

---

# stringsPair

Namespace: FAST.Strings

```csharp
public class stringsPair
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [stringsPair](./fast.strings.stringspair)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), XmlRootAttribute

## Fields

### **left**

```csharp
public string left;
```

### **right**

```csharp
public string right;
```

## Properties

### **Item1**

```csharp
public string Item1 { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Item2**

```csharp
public string Item2 { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **stringsPair()**

Constructor without arguments

```csharp
public stringsPair()
```

### **stringsPair(String, String)**

Constructor with two arguments

```csharp
public stringsPair(string left, string right)
```

#### Parameters

`left` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The left value

`right` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The right value

### **stringsPair(stringsPair)**

Constructor with stringsPair as argument

```csharp
public stringsPair(stringsPair otherPairToCopy)
```

#### Parameters

`otherPairToCopy` [stringsPair](./fast.strings.stringspair)<br>
stringPair to copy

### **stringsPair(Tuple&lt;String, String&gt;)**

Constructor with a strings tuple as argument

```csharp
public stringsPair(Tuple<string, string> tuple)
```

#### Parameters

`tuple` [Tuple&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.tuple-2)<br>
The strings Tuple

### **stringsPair(FastKeyValuePair&lt;String, String&gt;)**

```csharp
public stringsPair(FastKeyValuePair<string, string> keyPair)
```

#### Parameters

`keyPair` [FastKeyValuePair&lt;String, String&gt;](./fast.core.fastkeyvaluepair-2)<br>

### **stringsPair(KeyValuePair&lt;String, String&gt;)**

Constructor with KeyValuePair as argument

```csharp
public stringsPair(KeyValuePair<string, string> keyPair)
```

#### Parameters

`keyPair` [KeyValuePair&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.keyvaluepair-2)<br>

## Methods

### **ToString()**

Override method ToString()

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String

### **toDictionaryBasedOnLeft(IEnumerable&lt;stringsPair&gt;)**

Create a Dictionary having as key the left value and as value the right value

```csharp
public static Dictionary<string, string> toDictionaryBasedOnLeft(IEnumerable<stringsPair> stringsPairCollection)
```

#### Parameters

`stringsPairCollection` [IEnumerable&lt;stringsPair&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

#### Returns

[Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>
The Dictionary

### **toTuple(stringsPair)**

Convert stringsPairList to Tuple of strings;

```csharp
public static Tuple<string, string> toTuple(stringsPair stringsPairList)
```

#### Parameters

`stringsPairList` [stringsPair](./fast.strings.stringspair)<br>

#### Returns

[Tuple&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.tuple-2)<br>

### **createEnumerable(String[], String[])**

Convert to equal in size string arrays to enumerable collection

```csharp
public static IEnumerable<stringsPair> createEnumerable(String[] left, String[] right)
```

#### Parameters

`left` [String[]](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Array of left values

`right` [String[]](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Array of right values

#### Returns

[IEnumerable&lt;stringsPair&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
IEnumerable, the enumerable collection

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

---

[`< Back`](./)
