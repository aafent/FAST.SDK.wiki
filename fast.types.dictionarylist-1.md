[`< Back`](./)

---

# DictionaryList&lt;T&gt;

Namespace: FAST.Types

```csharp
public class DictionaryList<T> : , , , System.Collections.IEnumerable
```

#### Type Parameters

`T`<br>

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [DictionaryList&lt;T&gt;](./fast.types.dictionarylist-1)<br>
Implements IList&lt;T&gt;, ICollection&lt;T&gt;, IEnumerable&lt;T&gt;, [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerable)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [DefaultMemberAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.defaultmemberattribute)

## Properties

### **Item**

```csharp
public T Item { get; set; }
```

#### Property Value

T<br>

### **Count**

```csharp
public int Count { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **IsReadOnly**

```csharp
public bool IsReadOnly { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **DictionaryList()**

```csharp
public DictionaryList()
```

## Methods

### **IndexOf(T)**

```csharp
public int IndexOf(T item)
```

#### Parameters

`item` T<br>

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Insert(Int32, T)**

```csharp
public void Insert(int index, T item)
```

#### Parameters

`index` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`item` T<br>

### **RemoveAt(Int32)**

```csharp
public void RemoveAt(int index)
```

#### Parameters

`index` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Add(T)**

```csharp
public void Add(T item)
```

#### Parameters

`item` T<br>

### **Clear()**

```csharp
public void Clear()
```

### **Contains(T)**

```csharp
public bool Contains(T item)
```

#### Parameters

`item` T<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **CopyTo(T[], Int32)**

```csharp
public void CopyTo(T[] array, int arrayIndex)
```

#### Parameters

`array` T[]<br>

`arrayIndex` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Remove(T)**

```csharp
public bool Remove(T item)
```

#### Parameters

`item` T<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **GetEnumerator()**

```csharp
public IEnumerator<T> GetEnumerator()
```

#### Returns

IEnumerator&lt;T&gt;<br>

---

[`< Back`](./)
