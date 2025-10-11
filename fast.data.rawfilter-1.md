[`< Back`](./)

---

# rawFilter&lt;T&gt;

Namespace: FAST.Data

Example of use:

```csharp
public class rawFilter<T> : IfilterProvider`1
```

#### Type Parameters

`T`<br>

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [rawFilter&lt;T&gt;](./fast.data.rawfilter-1)<br>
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

### **rawFilter()**

```csharp
public rawFilter()
```

## Methods

### **to(String, String, String, Boolean)**

```csharp
public filterItem to(string vname, string operator, string value, bool isQuotable)
```

#### Parameters

`vname` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`operator` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`isQuotable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **to(String, String, Object)**

```csharp
public filterItem to(string vname, string operator, object value)
```

#### Parameters

`vname` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`operator` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **to(filterItem, String, filterItem)**

```csharp
public filterItem to(filterItem left, string operator, filterItem right)
```

#### Parameters

`left` [filterItem](./fast.data.filteritem)<br>

`operator` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`right` [filterItem](./fast.data.filteritem)<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **list(String, String, IEnumerable)**

```csharp
public filterItem list(string vname, string setOperator, IEnumerable values)
```

#### Parameters

`vname` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`setOperator` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`values` [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerable)<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **raw(String)**

Raw syntax to filter

```csharp
public filterItem raw(string rawSyntax)
```

#### Parameters

`rawSyntax` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Syntax for the filter

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **raw(String, String, String)**

Raw syntax to filter

```csharp
public filterItem raw(string rawLeftSyntax, string rawOperatorSyntax, string rawRightSyntax)
```

#### Parameters

`rawLeftSyntax` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
left part

`rawOperatorSyntax` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
the operator

`rawRightSyntax` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
right part

#### Returns

[filterItem](./fast.data.filteritem)<br>

---

[`< Back`](./)
