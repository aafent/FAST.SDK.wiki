[`< Back`](./)

---

# FastKeyValuePair&lt;TKey, TValue&gt;

Namespace: FAST.Core

Based on .NET's KeyValuePair.

```csharp
public class FastKeyValuePair<TKey, TValue>
```

#### Type Parameters

`TKey`<br>

`TValue`<br>

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [FastKeyValuePair&lt;TKey, TValue&gt;](./fast.core.fastkeyvaluepair-2)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **Key**

```csharp
public TKey Key { get; private set; }
```

#### Property Value

TKey<br>

### **Value**

```csharp
public TValue Value { get; private set; }
```

#### Property Value

TValue<br>

## Constructors

### **FastKeyValuePair(TKey, TValue)**

```csharp
public FastKeyValuePair(TKey key, TValue value)
```

#### Parameters

`key` TKey<br>

`value` TValue<br>

## Methods

### **ToString()**

Provides a string representation ([key, value]) of the key value pair.

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
