[`< Back`](./)

---

# fastKeyValuePair_Extensions

Namespace: FAST.Core

Extension methods for [FastKeyValuePair&lt;TKey, TValue&gt;](./fast.core.fastkeyvaluepair-2)

```csharp
public static class fastKeyValuePair_Extensions
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [fastKeyValuePair_Extensions](./fast.core.fastkeyvaluepair_extensions)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [ExtensionAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.extensionattribute)

## Methods

### **ToFastKeyValuePairs&lt;TKey, TValue&gt;(IDictionary&lt;TKey, TValue&gt;)**

Converts a [IDictionary&lt;TKey, TValue&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2) to an[IEnumerable&lt;T&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1) of [FastKeyValuePair&lt;TKey, TValue&gt;](./fast.core.fastkeyvaluepair-2).

```csharp
public static IEnumerable<FastKeyValuePair<TKey, TValue>> ToFastKeyValuePairs<TKey, TValue>(IDictionary<TKey, TValue> pairs)
```

#### Type Parameters

`TKey`<br>

`TValue`<br>

#### Parameters

`pairs` IDictionary&lt;TKey, TValue&gt;<br>

#### Returns

IEnumerable&lt;FastKeyValuePair&lt;TKey, TValue&gt;&gt;<br>

### **ToDictionary&lt;TKey, TValue&gt;(IEnumerable&lt;FastKeyValuePair&lt;TKey, TValue&gt;&gt;)**

Converts an [IEnumerable&lt;T&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1) of [FastKeyValuePair&lt;TKey, TValue&gt;](./fast.core.fastkeyvaluepair-2) to a [Dictionary&lt;TKey, TValue&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2).

```csharp
public static Dictionary<TKey, TValue> ToDictionary<TKey, TValue>(IEnumerable<FastKeyValuePair<TKey, TValue>> pairs)
```

#### Type Parameters

`TKey`<br>

`TValue`<br>

#### Parameters

`pairs` IEnumerable&lt;FastKeyValuePair&lt;TKey, TValue&gt;&gt;<br>

#### Returns

Dictionary&lt;TKey, TValue&gt;<br>

---

[`< Back`](./)
