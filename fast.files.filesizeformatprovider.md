[`< Back`](./)

---

# fileSizeFormatProvider

Namespace: FAST.Files

Format provider for file size values.
 
            Specify the format "fs" in the format string, optionally followed by the file number format (default is F2)

```csharp
public class fileSizeFormatProvider : System.IFormatProvider, System.ICustomFormatter
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [fileSizeFormatProvider](./fast.files.filesizeformatprovider)<br>
Implements [IFormatProvider](https://docs.microsoft.com/en-us/dotnet/api/system.iformatprovider), [ICustomFormatter](https://docs.microsoft.com/en-us/dotnet/api/system.icustomformatter)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Fields

### **FileSizeFormat**

File size format specifier

```csharp
public static string FileSizeFormat;
```

## Constructors

### **fileSizeFormatProvider()**

```csharp
public fileSizeFormatProvider()
```

**Remarks:**

Default unit names in English are:

```csharp
{"bytes", "KB", "MB", "GB", "TB"}
```

### **fileSizeFormatProvider(CultureInfo)**

Builds the format provider with the default unit names and a given inner format
 
            Default unit names in English are: {"bytes", "KB", "MB", "GB", "TB"}a

```csharp
public fileSizeFormatProvider(CultureInfo cultureInfo)
```

#### Parameters

`cultureInfo` [CultureInfo](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo)<br>

## Methods

### **GetFormat(Type)**

Returns an object that provides formatting services for the specified type.

```csharp
public object GetFormat(Type formatType)
```

#### Parameters

`formatType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
An object that specifies the type of format object to return.

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
An instance of the object specified by `formatType`, if the [IFormatProvider](https://docs.microsoft.com/en-us/dotnet/api/system.iformatprovider) implementation can supply that type of object; otherwise, null.

### **Format(String, Object, IFormatProvider)**

Converts the value of a specified object to an equivalent string representation using specified format and culture-specific formatting information.

```csharp
public string Format(string format, object arg, IFormatProvider formatProvider)
```

#### Parameters

`format` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A format string containing formatting specifications.

`arg` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
An object to format.

`formatProvider` [IFormatProvider](https://docs.microsoft.com/en-us/dotnet/api/system.iformatprovider)<br>
An [IFormatProvider](https://docs.microsoft.com/en-us/dotnet/api/system.iformatprovider) object that supplies format information about the current instance.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string representation of the value of `arg`, formatted as specified by `format` and `formatProvider`.

---

[`< Back`](./)
