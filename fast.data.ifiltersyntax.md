[`< Back`](./)

---

# IfilterSyntax

Namespace: FAST.Data

```csharp
public interface IfilterSyntax
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **concat(String, filterItem)**

```csharp
filterItem concat(string operator, filterItem operand)
```

#### Parameters

`operator` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`operand` [filterItem](./fast.data.filteritem)<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **concat(filterItem, String, filterItem)**

```csharp
filterItem concat(filterItem left, string operator, filterItem right)
```

#### Parameters

`left` [filterItem](./fast.data.filteritem)<br>

`operator` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`right` [filterItem](./fast.data.filteritem)<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **asParameter(Int32, Object)**

```csharp
filterItem asParameter(int count, object value)
```

#### Parameters

`count` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`value` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **asCollection(Int32&, IEnumerable)**

```csharp
filterItem asCollection(Int32& countStart, IEnumerable values)
```

#### Parameters

`countStart` [Int32&](https://docs.microsoft.com/en-us/dotnet/api/system.int32&)<br>

`values` [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerable)<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **asSubject(String)**

```csharp
filterItem asSubject(string subjectValue)
```

#### Parameters

`subjectValue` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[filterItem](./fast.data.filteritem)<br>

### **fieldName(String)**

```csharp
string fieldName(string name)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **operatorToString(filterSyntaxOperators)**

```csharp
string operatorToString(filterSyntaxOperators operator)
```

#### Parameters

`operator` [filterSyntaxOperators](./fast.data.filtersyntaxoperators)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **valueForOperators(filterSyntaxOperators)**

```csharp
string valueForOperators(filterSyntaxOperators operator)
```

#### Parameters

`operator` [filterSyntaxOperators](./fast.data.filtersyntaxoperators)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **methodToOperator(filterSyntaxMethods)**

```csharp
Tuple<string, string, string> methodToOperator(filterSyntaxMethods method)
```

#### Parameters

`method` [filterSyntaxMethods](./fast.data.filtersyntaxmethods)<br>

#### Returns

[Tuple&lt;String, String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.tuple-3)<br>

---

[`< Back`](./)
