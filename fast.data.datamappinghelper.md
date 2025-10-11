[`< Back`](./)

---

# dataMappingHelper

Namespace: FAST.Data

Helper class with methods and AddOns to the Data Structures

```csharp
public static class dataMappingHelper
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [dataMappingHelper](./fast.data.datamappinghelper)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **castValue(Type, String)**

Cast a string value to given type

```csharp
public static object castValue(Type toType, string value)
```

#### Parameters

`toType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The type to return

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string value to be casted

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The value casted to the requested type

### **allAddOns(IdataMappingAddOnsCollection)**

Add all AddOns to the collection

```csharp
public static void allAddOns(IdataMappingAddOnsCollection addOns)
```

#### Parameters

`addOns` [IdataMappingAddOnsCollection](./fast.data.idatamappingaddonscollection)<br>
The collection

### **lettersOnly(String, Object)**

Add-Ons Rule: Keep only letters

```csharp
public static object lettersOnly(string args, object input)
```

#### Parameters

`args` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
N/A

`input` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The input value

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The output value

### **numbersOnly(String, Object)**

Add-Ons Rule: Keep only numbers

```csharp
public static object numbersOnly(string args, object input)
```

#### Parameters

`args` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
N/A

`input` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The input value

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The output value

### **firstCharacters(String, Object)**

Add-Ons Rule: Keep the N first characters

```csharp
public static object firstCharacters(string args, object input)
```

#### Parameters

`args` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Number, the number of characters to keep

`input` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The input value

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The output value

### **reverse(String, Object)**

Add-Ons Rule: Reverse the string (LTR)

```csharp
public static object reverse(string args, object input)
```

#### Parameters

`args` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
N/A

`input` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The input value

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The output value

---

[`< Back`](./)
