[`< Back`](./)

---

# IdataMappingAddOnsCollection

Namespace: FAST.Data

Interface for Data Mapping AddOns Collections

```csharp
public interface IdataMappingAddOnsCollection
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Properties

### **addOns**

The AddOns collection

```csharp
public abstract Dictionary<string, Func<string, object, object>> addOns { get; }
```

#### Property Value

[Dictionary&lt;String, Func&lt;String, Object, Object&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>

## Methods

### **add(String, Func&lt;String, Object, Object&gt;)**

Method to add an AddOn to the collection

```csharp
void add(string name, Func<string, object, object> addOnMethod)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`addOnMethod` [Func&lt;String, Object, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-3)<br>

---

[`< Back`](./)
