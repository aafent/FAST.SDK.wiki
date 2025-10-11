[`< Back`](./)

---

# validationHelper

Namespace: FAST.Strings

```csharp
public static class validationHelper
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [validationHelper](./fast.strings.validationhelper)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **isNumeric(Object, NumberStyles, IFormatProvider)**

```csharp
public static bool isNumeric(object Expression, NumberStyles style, IFormatProvider formatProvider)
```

#### Parameters

`Expression` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

`style` [NumberStyles](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.numberstyles)<br>

`formatProvider` [IFormatProvider](https://docs.microsoft.com/en-us/dotnet/api/system.iformatprovider)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isNumeric(String)**

IsNumeric checks if a string is a valid floating value

```csharp
public static bool isNumeric(string value)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Boolean True if isNumeric else False

**Remarks:**



### **verifyRomanianCNP(String, Boolean)**

```csharp
public static bool verifyRomanianCNP(string cnp, bool throwException)
```

#### Parameters

`cnp` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`throwException` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **verifyRomanianCNP(String, String&)**

```csharp
public static bool verifyRomanianCNP(string cnp, String& errorText)
```

#### Parameters

`cnp` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`errorText` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isGreekVATNumberValid(String, Boolean)**

```csharp
public static bool isGreekVATNumberValid(string VAT, bool permitLeadingLetters)
```

#### Parameters

`VAT` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`permitLeadingLetters` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isAlpha(String)**

Checks if the String contains only Unicode letters.
 null will return false. An empty String ("") will return false.

```csharp
public static bool isAlpha(string value)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string to check if is Alpha

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true if only contains letters, and is non-null

### **isAlphaNumeric(String)**

Checks if the String contains only Unicode letters, digits.
 null will return false. An empty String ("") will return false.

```csharp
public static bool isAlphaNumeric(string value)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string to check if is Alpha or Numeric

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

---

[`< Back`](./)
