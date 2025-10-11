[`< Back`](./)

---

# anonymousHelper

Namespace: FAST.Core

Anonymous type helper
 Methods for creating anonymous type dynamically.

```csharp
public static class anonymousHelper
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [anonymousHelper](./fast.core.anonymoushelper)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **CreateObject(IDictionary&lt;String, Object&gt;)**

Creates an object from an anonymous type with the specified name/value pairs.

```csharp
public static object CreateObject(IDictionary<string, object> valueDictionary)
```

#### Parameters

`valueDictionary` [IDictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2)<br>
mappings of property names to values

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
the object

### **CreateObject(IDictionary&lt;String, Object&gt;, Type)**

Creates an object for the specified name/value pairs with the specified anonymous type.

```csharp
public static object CreateObject(IDictionary<string, object> valueDictionary, Type anonymousType)
```

#### Parameters

`valueDictionary` [IDictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2)<br>
mappings of property names to values

`anonymousType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
the anonymous type to use for the resulting object

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
the object

**Remarks:**

This version of the `CreateObject` method can be used when you need more control 
 over how the anonymous type is generated.

### **CreateType(IEnumerable&lt;FastKeyValuePair&lt;String, Type&gt;&gt;)**

Creates an anonymous type for the specified property name/type pairs.

```csharp
public static Type CreateType(IEnumerable<FastKeyValuePair<string, Type>> typePairs)
```

#### Parameters

`typePairs` [IEnumerable&lt;FastKeyValuePair&lt;String, Type&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
mappings of property names to types

#### Returns

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
the anonymous type

### **CreateType(IEnumerable&lt;FastKeyValuePair&lt;String, Type&gt;&gt;, Boolean)**

Creates an anonymous type that may be mutable for the specified property name/type pairs.

```csharp
public static Type CreateType(IEnumerable<FastKeyValuePair<string, Type>> typePairs, bool isMutable)
```

#### Parameters

`typePairs` [IEnumerable&lt;FastKeyValuePair&lt;String, Type&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
mappings of property names to types

`isMutable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true if the anonymous type's properties should have setters

#### Returns

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
the anonymous type

### **CreateType(IEnumerable&lt;FastKeyValuePair&lt;String, Type&gt;&gt;, Boolean, Type)**

Creates an anonymous type that may be mutable for the specified property name/type pairs with the (optional) parent type.

```csharp
public static Type CreateType(IEnumerable<FastKeyValuePair<string, Type>> typePairs, bool isMutable, Type parent)
```

#### Parameters

`typePairs` [IEnumerable&lt;FastKeyValuePair&lt;String, Type&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
mappings of property names to types

`isMutable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true if the anonymous type's properties should have setters

`parent` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
the parent of the anonymous type, or null to not specify a base type

#### Returns

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
the anonymous type

### **CreateGenericTypeDefinition(IEnumerable&lt;String&gt;)**

Creates an anonymous generic type definition for the specified property names.

```csharp
public static Type CreateGenericTypeDefinition(IEnumerable<string> propertyNames)
```

#### Parameters

`propertyNames` [IEnumerable&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
the property names

#### Returns

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
the anonymous generic type definition

### **CreateGenericTypeDefinition(IEnumerable&lt;String&gt;, Boolean)**

Creates an anonymous generic type definition that may be mutable with the specified property names.

```csharp
public static Type CreateGenericTypeDefinition(IEnumerable<string> propertyNames, bool isMutable)
```

#### Parameters

`propertyNames` [IEnumerable&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
the property names

`isMutable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true if the properties should have setters

#### Returns

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
the anonymous generic type definition

### **CreateGenericTypeDefinition(IEnumerable&lt;String&gt;, Boolean, Type)**

Creates an anonymous generic type definition that may be mutable for the specified property names and (optional) parent type.

```csharp
public static Type CreateGenericTypeDefinition(IEnumerable<string> propertyNames, bool isMutable, Type parent)
```

#### Parameters

`propertyNames` [IEnumerable&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
the property names

`isMutable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true if the properties should have setters

`parent` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
the parent class of the anonymous type, or null if it has no parent class

#### Returns

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
the anonymous generic type definition

### **CreateField&lt;T&gt;(T)**

Creates a static field in a new class and initializes it with the provided `value`.

```csharp
public static FieldInfo CreateField<T>(T value)
```

#### Type Parameters

`T`<br>
The type of the field.

#### Parameters

`value` T<br>
The value to initialize the field with.

#### Returns

[FieldInfo](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.fieldinfo)<br>
The newly created static field.

---

[`< Back`](./)
