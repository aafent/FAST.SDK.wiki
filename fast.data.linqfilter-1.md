[`< Back`](./)

---

# linqFilter&lt;T&gt;

Namespace: FAST.Data

```csharp
public class linqFilter<T> : IfilterProvider`1
```

#### Type Parameters

`T`<br>

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [linqFilter&lt;T&gt;](./fast.data.linqfilter-1)<br>
Implements IfilterProvider&lt;T&gt;<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **syntax**

```csharp
public T syntax { get; set; }
```

#### Property Value

T<br>

## Constructors

### **linqFilter()**

```csharp
public linqFilter()
```

## Methods

### **to&lt;F&gt;(Expression&lt;Func&lt;F, Boolean&gt;&gt;)**

```csharp
public filterItem to<F>(Expression<Func<F, bool>> expression)
```

#### Type Parameters

`F`<br>

#### Parameters

`expression` Expression&lt;Func&lt;F, Boolean&gt;&gt;<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **to&lt;F&gt;(filterItem, String, Expression&lt;Func&lt;F, Boolean&gt;&gt;)**

```csharp
public filterItem to<F>(filterItem filters, string operator, Expression<Func<F, bool>> expression)
```

#### Type Parameters

`F`<br>

#### Parameters

`filters` [filterItem](./fast.data.filteritem)<br>

`operator` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`expression` Expression&lt;Func&lt;F, Boolean&gt;&gt;<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **to&lt;F&gt;(filterItem, filterSyntaxOperators, Expression&lt;Func&lt;F, Boolean&gt;&gt;)**

```csharp
public filterItem to<F>(filterItem filters, filterSyntaxOperators operator, Expression<Func<F, bool>> expression)
```

#### Type Parameters

`F`<br>

#### Parameters

`filters` [filterItem](./fast.data.filteritem)<br>

`operator` [filterSyntaxOperators](./fast.data.filtersyntaxoperators)<br>

`expression` Expression&lt;Func&lt;F, Boolean&gt;&gt;<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

---

[`< Back`](./)
