[`< Back`](./)

---

# filterSyntaxForAnsiSQL

Namespace: FAST.Data

```csharp
public class filterSyntaxForAnsiSQL : IfilterSyntax
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [filterSyntaxForAnsiSQL](./fast.data.filtersyntaxforansisql)<br>
Implements [IfilterSyntax](./fast.data.ifiltersyntax)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Constructors

### **filterSyntaxForAnsiSQL()**

```csharp
public filterSyntaxForAnsiSQL()
```

## Methods

### **concat(String, filterItem)**

```csharp
public filterItem concat(string operator, filterItem operand)
```

#### Parameters

`operator` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`operand` [filterItem](./fast.data.filteritem)<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **concat(filterItem, String, filterItem)**

```csharp
public filterItem concat(filterItem left, string operator, filterItem right)
```

#### Parameters

`left` [filterItem](./fast.data.filteritem)<br>

`operator` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`right` [filterItem](./fast.data.filteritem)<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **asParameter(Int32, Object)**

```csharp
public filterItem asParameter(int count, object value)
```

#### Parameters

`count` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`value` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **asCollection(Int32&, IEnumerable)**

```csharp
public filterItem asCollection(Int32& countStart, IEnumerable values)
```

#### Parameters

`countStart` [Int32&](https://docs.microsoft.com/en-us/dotnet/api/system.int32&)<br>

`values` [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerable)<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **asSubject(String)**

```csharp
public filterItem asSubject(string subjectValue)
```

#### Parameters

`subjectValue` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **fieldName(String)**

```csharp
public string fieldName(string name)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **operatorToString(filterSyntaxOperators)**

```csharp
public string operatorToString(filterSyntaxOperators operator)
```

#### Parameters

`operator` [filterSyntaxOperators](./fast.data.filtersyntaxoperators)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **valueForOperators(filterSyntaxOperators)**

```csharp
public string valueForOperators(filterSyntaxOperators operator)
```

#### Parameters

`operator` [filterSyntaxOperators](./fast.data.filtersyntaxoperators)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **methodToOperator(filterSyntaxMethods)**

return the operator, the prefix and the suffix

```csharp
public Tuple<string, string, string> methodToOperator(filterSyntaxMethods method)
```

#### Parameters

`method` [filterSyntaxMethods](./fast.data.filtersyntaxmethods)<br>

#### Returns

[Tuple&lt;String, String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.tuple-3)<br>

### **and(filterItem, filterItem, filterItem[])**

```csharp
public static filterItem and(filterItem a1, filterItem a2, filterItem[] arg)
```

#### Parameters

`a1` [filterItem](./fast.data.filteritem)<br>

`a2` [filterItem](./fast.data.filteritem)<br>

`arg` [filterItem[]](./fast.data.filteritem)<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

---

[`< Back`](./)
