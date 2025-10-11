[`< Back`](./)

---

# genericsHelper

Namespace: FAST.Core

A collection of helper methods for generics

```csharp
public static class genericsHelper
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [genericsHelper](./fast.core.genericshelper)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **initializeArray&lt;T&gt;(Int32)**

Initialize an array of objects of type T

```csharp
public static T[] initializeArray<T>(int length)
```

#### Type Parameters

`T`<br>
Type

#### Parameters

`length` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The initial Length

#### Returns

T[]<br>
The initialized array

### **initializeArrayWithDefault&lt;T&gt;(Int32)**

Initialize an array of objects of type T with default values

```csharp
public static T[] initializeArrayWithDefault<T>(int length)
```

#### Type Parameters

`T`<br>
Type

#### Parameters

`length` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The initial Length

#### Returns

T[]<br>
The initialized array

### **swap&lt;T&gt;(T&, T&)**

Swap two values of type T

```csharp
public static void swap<T>(T& input1, T& input2)
```

#### Type Parameters

`T`<br>

#### Parameters

`input1` T&<br>

`input2` T&<br>

### **tryToGetObjectByNameFromDictionary&lt;T&gt;(IDictionary&lt;String, Object&gt;, String, T&)**

Try to get an object of type T from a dictionary by its name

```csharp
public static bool tryToGetObjectByNameFromDictionary<T>(IDictionary<string, object> TempData, string variableName, T& model)
```

#### Type Parameters

`T`<br>

#### Parameters

`TempData` [IDictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2)<br>

`variableName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`model` T&<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **toListOfDictionaries&lt;TKey, TValue&gt;(Dictionary`2[])**

Convert an array of dictionaries to a list of dictionaries

```csharp
public static List<Dictionary<TKey, TValue>> toListOfDictionaries<TKey, TValue>(Dictionary`2[] dictionaries)
```

#### Type Parameters

`TKey`<br>

`TValue`<br>

#### Parameters

`dictionaries` Dictionary`2[]<br>

#### Returns

List&lt;Dictionary&lt;TKey, TValue&gt;&gt;<br>

### **mergeDictionaries&lt;TKey, TValue&gt;(IEnumerable&lt;Dictionary&lt;TKey, TValue&gt;&gt;)**

```csharp
public static Dictionary<TKey, TValue> mergeDictionaries<TKey, TValue>(IEnumerable<Dictionary<TKey, TValue>> dictionaries)
```

#### Type Parameters

`TKey`<br>

`TValue`<br>

#### Parameters

`dictionaries` IEnumerable&lt;Dictionary&lt;TKey, TValue&gt;&gt;<br>

#### Returns

Dictionary&lt;TKey, TValue&gt;<br>

### **mergeDictionaries&lt;TKey, TValue&gt;(Dictionary&lt;TKey, TValue&gt;, Dictionary&lt;TKey, TValue&gt;, Dictionary&lt;TKey, TValue&gt;, Dictionary&lt;TKey, TValue&gt;)**

```csharp
public static Dictionary<TKey, TValue> mergeDictionaries<TKey, TValue>(Dictionary<TKey, TValue> dic1, Dictionary<TKey, TValue> dic2, Dictionary<TKey, TValue> dic3, Dictionary<TKey, TValue> dic4)
```

#### Type Parameters

`TKey`<br>

`TValue`<br>

#### Parameters

`dic1` Dictionary&lt;TKey, TValue&gt;<br>

`dic2` Dictionary&lt;TKey, TValue&gt;<br>

`dic3` Dictionary&lt;TKey, TValue&gt;<br>

`dic4` Dictionary&lt;TKey, TValue&gt;<br>

#### Returns

Dictionary&lt;TKey, TValue&gt;<br>

### **EnumNamedValues&lt;T&gt;()**

Convert enumeration to dictionary

```csharp
public static Dictionary<int, string> EnumNamedValues<T>()
```

#### Type Parameters

`T`<br>

#### Returns

[Dictionary&lt;Int32, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>

### **EnumToEnumerable&lt;T&gt;()**

Convert an Enum type to enumerable

```csharp
public static IEnumerable<T> EnumToEnumerable<T>()
```

#### Type Parameters

`T`<br>

#### Returns

IEnumerable&lt;T&gt;<br>

---

[`< Back`](./)
