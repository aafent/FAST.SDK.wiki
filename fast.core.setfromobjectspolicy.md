[`< Back`](./)

---

# setFromObjectsPolicy

Namespace: FAST.Core

Defines the policy for setting values from objects.

```csharp
public class setFromObjectsPolicy
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [setFromObjectsPolicy](./fast.core.setfromobjectspolicy)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Fields

### **ignoreNulls**

If true, null values will be ignored when setting values from objects.

```csharp
public bool ignoreNulls;
```

### **ignoreEmptyStrings**

If true, empty strings will be ignored when setting values from objects.

```csharp
public bool ignoreEmptyStrings;
```

### **ignoreZeroNumerics**

If true, zero numeric values will be ignored when setting values from objects.

```csharp
public bool ignoreZeroNumerics;
```

## Properties

### **dbData**

Creates a new instance of setFromObjectsPolicy with default settings.

```csharp
public static setFromObjectsPolicy dbData { get; }
```

#### Property Value

[setFromObjectsPolicy](./fast.core.setfromobjectspolicy)<br>

## Constructors

### **setFromObjectsPolicy()**

```csharp
public setFromObjectsPolicy()
```

---

[`< Back`](./)
