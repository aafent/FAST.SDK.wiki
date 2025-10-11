[`< Back`](./)

---

# typeHelper

Namespace: FAST.Core

Helper class for type operations

```csharp
public static class typeHelper
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [typeHelper](./fast.core.typehelper)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **isSimpleType(Type)**

Check if a type is a simple typoe

```csharp
public static bool isSimpleType(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The input type

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if it is

### **isAnyOf(Type, Type)**

Check if type is in a collection of types

```csharp
public static bool isAnyOf(Type typeToCheck, Type type)
```

#### Parameters

`typeToCheck` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The type to check for it

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The collection of types (one item)

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if found in the collection

### **isAnyOf(Type, Type, Type)**

Check if type is in a collection of types

```csharp
public static bool isAnyOf(Type typeToCheck, Type type1, Type type2)
```

#### Parameters

`typeToCheck` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The type to check for it

`type1` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The collection of types (1st item)

`type2` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The collection of types (2nd item)

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if found in the collection

### **isAnyOf(Type, Type[])**

Check if type is in a collection of types

```csharp
public static bool isAnyOf(Type typeToCheck, Type[] types)
```

#### Parameters

`typeToCheck` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The type to check for it

`types` [Type[]](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The collection of types (many items)

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if found in the collection

### **isNumeric(Type)**

Check if the type is Numeric

```csharp
public static bool isNumeric(Type typeToCheck)
```

#### Parameters

`typeToCheck` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
Type to Check

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
bool, true is type is numeric

### **isDate(Type)**

Check if the type contains a Date

```csharp
public static bool isDate(Type typeToCheck)
```

#### Parameters

`typeToCheck` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
Type to Check

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
bool, true is type contains date

### **isTime(Type)**

Check if the type contains a Time

```csharp
public static bool isTime(Type typeToCheck)
```

#### Parameters

`typeToCheck` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
Type to Check

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
bool, true is type contains Time

### **getTypeOrDefault(Object)**

Get the type of the input or if it is null get Object as type

```csharp
public static Type getTypeOrDefault(object input)
```

#### Parameters

`input` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The input instance or null

#### Returns

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
Type, the type of the input

---

[`< Back`](./)
