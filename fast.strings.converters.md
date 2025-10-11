[`< Back`](./)

---

# converters

Namespace: FAST.Strings

```csharp
public class converters
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [converters](./fast.strings.converters)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Constructors

### **converters()**

```csharp
public converters()
```

## Methods

### **uriToString(String, String)**

```csharp
public static string uriToString(string url, string fileNameToStore)
```

#### Parameters

`url` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`fileNameToStore` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **uriToString(Uri, String)**

```csharp
public static string uriToString(Uri uri, string fileNameToStore)
```

#### Parameters

`uri` Uri<br>

`fileNameToStore` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **fileToString(String, Boolean, String)**

```csharp
public static string fileToString(string fileName, bool useAppendLine, string encodingName)
```

#### Parameters

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`useAppendLine` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`encodingName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **fileToString(String, Boolean, Encoding)**

```csharp
public static string fileToString(string fileName, bool useAppendLine, Encoding fileEncoding)
```

#### Parameters

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`useAppendLine` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`fileEncoding` [Encoding](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **stringToFile(String, String)**

```csharp
public static void stringToFile(string fileName, string content)
```

#### Parameters

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`content` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **stringToFile(String, String, Encoding)**

```csharp
public static void stringToFile(string fileName, string content, Encoding encoding)
```

#### Parameters

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`content` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`encoding` [Encoding](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding)<br>

### **stringToFile(String, String, Boolean, Encoding)**

```csharp
public static void stringToFile(string fileName, string content, bool append, Encoding encoding)
```

#### Parameters

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`content` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`append` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`encoding` [Encoding](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding)<br>

### **generateStreamFromString(String)**

```csharp
public static Stream generateStreamFromString(string input)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)<br>

### **stringToFileAsByteArray(String, String)**

```csharp
public static void stringToFileAsByteArray(string fileName, string content)
```

#### Parameters

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`content` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **isNumeric(Object, NumberStyles, IFormatProvider)**

#### Caution

This method has been deprecated. Use validationHelper.isNumeric instead.

---

```csharp
public static bool isNumeric(object Expression, NumberStyles style, IFormatProvider formatProvider)
```

#### Parameters

`Expression` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

`style` [NumberStyles](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.numberstyles)<br>

`formatProvider` [IFormatProvider](https://docs.microsoft.com/en-us/dotnet/api/system.iformatprovider)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **toInvariantCultureString(Object)**

```csharp
public static string toInvariantCultureString(object value)
```

#### Parameters

`value` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **toDecimalIrrelevant(String, Boolean)**

```csharp
public static decimal toDecimalIrrelevant(string value, bool useEN_US)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`useEN_US` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[Decimal](https://docs.microsoft.com/en-us/dotnet/api/system.decimal)<br>

### **toStringsPair(String, String)**

```csharp
public static stringsPair toStringsPair(string input, string delimeter)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`delimeter` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[stringsPair](./fast.strings.stringspair)<br>

### **hexStringToByteArray(String)**

```csharp
public static Byte[] hexStringToByteArray(string hex)
```

#### Parameters

`hex` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

### **toBoolean(String, Boolean)**

```csharp
public static bool toBoolean(string userText, bool nonParsingDefault)
```

#### Parameters

`userText` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`nonParsingDefault` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **toRedable(Exception)**

```csharp
public static string toRedable(Exception ex)
```

#### Parameters

`ex` [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **base64Encode(String)**

```csharp
public static string base64Encode(string plainText)
```

#### Parameters

`plainText` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **base64Decode(String)**

```csharp
public static string base64Decode(string base64EncodedData)
```

#### Parameters

`base64EncodedData` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **sensitiveValueToConfigValue(String, String)**

```csharp
public static string sensitiveValueToConfigValue(string readersPassword, string sensitiveValue)
```

#### Parameters

`readersPassword` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`sensitiveValue` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **configValueToSensitiveValue(String, String)**

```csharp
public static string configValueToSensitiveValue(string readersPassword, string sensitiveValue)
```

#### Parameters

`readersPassword` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`sensitiveValue` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **objectToCompactString&lt;T&gt;(T)**

```csharp
public static string objectToCompactString<T>(T inputObject)
```

#### Type Parameters

`T`<br>

#### Parameters

`inputObject` T<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **compactStringToObject&lt;T&gt;(String)**

```csharp
public static T compactStringToObject<T>(string inputCompactString)
```

#### Type Parameters

`T`<br>

#### Parameters

`inputCompactString` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

T<br>

### **compactStringToString(String)**

```csharp
public static string compactStringToString(string inputCompactString)
```

#### Parameters

`inputCompactString` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **formatCurrency(String, Decimal)**

Example:
 Console.WriteLine(FormatCurrency("USD", 1230.56M));
 Console.WriteLine(FormatCurrency("USD", 1230.00M));
 Console.WriteLine(FormatCurrency("VND", 1200000M));

```csharp
public static string formatCurrency(string currencyCode, decimal amount)
```

#### Parameters

`currencyCode` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`amount` [Decimal](https://docs.microsoft.com/en-us/dotnet/api/system.decimal)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **hexToBytes(String)**

Hexadecimals to bytes.

```csharp
public static Byte[] hexToBytes(string hex)
```

#### Parameters

`hex` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The hexadecimal.

#### Returns

[Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>
System.Byte[].

### **bytesToHex(Byte[])**

Byteses to hexadecimal.

```csharp
public static string bytesToHex(Byte[] bytes)
```

#### Parameters

`bytes` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>
The bytes.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
System.String.

---

[`< Back`](./)
