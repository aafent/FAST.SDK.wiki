[`< Back`](./)

---

# naturalTimeFormatProvider

Namespace: FAST.Types

It formats a [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime) in a pretty way, considering minutes to months.

```csharp
public class naturalTimeFormatProvider : System.IFormatProvider, System.ICustomFormatter
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [naturalTimeFormatProvider](./fast.types.naturaltimeformatprovider)<br>
Implements [IFormatProvider](https://docs.microsoft.com/en-us/dotnet/api/system.iformatprovider), [ICustomFormatter](https://docs.microsoft.com/en-us/dotnet/api/system.icustomformatter)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Fields

### **FormatPretty**

```csharp
public static string FormatPretty;
```

## Constructors

### **naturalTimeFormatProvider()**

Default constructor

```csharp
public naturalTimeFormatProvider()
```

### **naturalTimeFormatProvider(CultureInfo)**

Default constructor. Use this to override [CultureInfo.CurrentUICulture](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.currentuiculture)

```csharp
public naturalTimeFormatProvider(CultureInfo cultureInfo)
```

#### Parameters

`cultureInfo` [CultureInfo](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo)<br>
culture. If null, [CultureInfo.CurrentCulture](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.currentculture) will be used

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
