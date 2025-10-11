[`< Back`](./)

---

# enumHelper

Namespace: FAST.Core

The enumeration helper (Enumerable, Enum)

```csharp
public class enumHelper
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [enumHelper](./fast.core.enumhelper)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Constructors

### **enumHelper()**

```csharp
public enumHelper()
```

## Methods

### **toList&lt;T&gt;()**

Convert an Enumeration to list

```csharp
public static List<T> toList<T>()
```

#### Type Parameters

`T`<br>
The Enumeration

#### Returns

List&lt;T&gt;<br>
A list of type T

### **repeat&lt;T&gt;(IEnumerable&lt;T&gt;, Int32)**

```csharp
public static IEnumerable<T> repeat<T>(IEnumerable<T> source, int times)
```

#### Type Parameters

`T`<br>

#### Parameters

`source` IEnumerable&lt;T&gt;<br>

`times` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

IEnumerable&lt;T&gt;<br>

### **pickRandom&lt;T&gt;(IEnumerable&lt;T&gt;)**

Return a random item for an IEnumerable T

```csharp
public static T pickRandom<T>(IEnumerable<T> source)
```

#### Type Parameters

`T`<br>

#### Parameters

`source` IEnumerable&lt;T&gt;<br>
The source.

#### Returns

T<br>
T.

### **pickRandom&lt;T&gt;(IEnumerable&lt;T&gt;, Int32)**

Return a random item for an IEnumerable T

```csharp
public static IEnumerable<T> pickRandom<T>(IEnumerable<T> source, int count)
```

#### Type Parameters

`T`<br>

#### Parameters

`source` IEnumerable&lt;T&gt;<br>
The source.

`count` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The count.

#### Returns

IEnumerable&lt;T&gt;<br>
IEnumerable&lt;T&gt;.

### **shuffle&lt;T&gt;(IEnumerable&lt;T&gt;)**

Return source ordered by a new Guid

```csharp
public static IEnumerable<T> shuffle<T>(IEnumerable<T> source)
```

#### Type Parameters

`T`<br>

#### Parameters

`source` IEnumerable&lt;T&gt;<br>
The source.

#### Returns

IEnumerable&lt;T&gt;<br>
IEnumerable&lt;T&gt;.

### **getDescription&lt;T&gt;(T)**

Gets the description.

```csharp
public static string getDescription<T>(T enumerationValue)
```

#### Type Parameters

`T`<br>

#### Parameters

`enumerationValue` T<br>
The enumeration value.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
System.String.

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
EnumerationValue must be of Enum type - enumerationValue

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
EnumerationValue must be of Enum type - enumerationValue

### **getLocalizedDescription(Enum)**

Gets localized description

```csharp
public static string getLocalizedDescription(Enum value)
```

#### Parameters

`value` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>
The enum.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
System.String.

### **toEnum&lt;T&gt;(String)**

Extension method to return an enum value of type T for the given string.

```csharp
public static T toEnum<T>(string value)
```

#### Type Parameters

`T`<br>

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The value.

#### Returns

T<br>
T.

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>
T must be an Enumeration type.

### **toEnum&lt;T&gt;(Int32)**

Extension method to return an enum value of type T for the given int.

```csharp
public static T toEnum<T>(int value)
```

#### Type Parameters

`T`<br>

#### Parameters

`value` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The value.

#### Returns

T<br>
T.

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>
T must be an Enumeration type.

### **emptyIfNull&lt;T&gt;(IEnumerable&lt;T&gt;)**

Empty enumerable if it is null

```csharp
public static IEnumerable<T> emptyIfNull<T>(IEnumerable<T> source)
```

#### Type Parameters

`T`<br>
The input type

#### Parameters

`source` IEnumerable&lt;T&gt;<br>
The input source

#### Returns

IEnumerable&lt;T&gt;<br>
Enumeration of the input Type. The source of empty

---

[`< Back`](./)
