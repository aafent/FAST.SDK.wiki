[`< Back`](./)

---

# synonymsAttribute

Namespace: FAST.Core

Attribute to define synonyms for a property or field in a class.

```csharp
public class synonymsAttribute : System.Attribute
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Attribute](https://docs.microsoft.com/en-us/dotnet/api/system.attribute) → [synonymsAttribute](./fast.core.synonymsattribute)<br>
Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute), [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [AttributeUsageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.attributeusageattribute)

## Fields

### **columnNames**

Array of synonyms for the property or field.

```csharp
public String[] columnNames;
```

## Properties

### **TypeId**

```csharp
public object TypeId { get; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

## Constructors

### **synonymsAttribute(String[])**

Constructor to initialize the synonyms attribute with an array of column names.

```csharp
public synonymsAttribute(String[] columnNames)
```

#### Parameters

`columnNames` [String[]](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
