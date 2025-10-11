[`< Back`](./)

---

# libraryItem

Namespace: FAST.Core.FileSystem

Library items main class

```csharp
public class libraryItem : IlibraryItem
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [libraryItem](./fast.core.filesystem.libraryitem)<br>
Implements [IlibraryItem](./fast.core.filesystem.ilibraryitem)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **library**

The Library name

```csharp
public string library { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **name**

The name of the Item in the Library

```csharp
public string name { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **friendlyName**

A Friendly name (user friendly)

```csharp
public string friendlyName { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **libraryItem()**

Contractor without arguments

```csharp
public libraryItem()
```

### **libraryItem(String, String)**

Constructor with a Library Item as arguments

```csharp
public libraryItem(string library, string name)
```

#### Parameters

`library` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Library name

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Item name in the Library

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>

## Methods

### **toTuple()**

Convert item to Tuple

```csharp
public Tuple<string, string> toTuple()
```

#### Returns

[Tuple&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.tuple-2)<br>
Tuple of two strings, the Library name and the Item name

### **toKeyValuePair()**

```csharp
public FastKeyValuePair<string, string> toKeyValuePair()
```

#### Returns

[FastKeyValuePair&lt;String, String&gt;](./fast.core.fastkeyvaluepair-2)<br>

### **ToString()**

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
