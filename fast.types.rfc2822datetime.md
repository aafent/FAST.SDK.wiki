[`< Back`](./)

---

# rfc2822DateTime

Namespace: FAST.Types

Class used to decode RFC 2822 Date header fields.

```csharp
public static class rfc2822DateTime
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [rfc2822DateTime](./fast.types.rfc2822datetime)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **CustomDateTimeFormats**

Custom DateTime formats - will be tried if cannot parse the dateInput string using the default method
 Specified using formats at http://msdn.microsoft.com/en-us/library/8kb3ddd4%28v=vs.110%29.aspx
 One format per string in the array

```csharp
public static String[] CustomDateTimeFormats { private get; set; }
```

#### Property Value

[String[]](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **stringToDate(String)**

Converts a string in RFC 2822 format into a [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime) object

```csharp
public static DateTime stringToDate(string inputDate)
```

#### Parameters

`inputDate` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The date to convert

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
A valid [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime) object, which represents the same time as the string that was converted. 
 If `inputDate` is not a valid date representation, then [DateTime.MinValue](https://docs.microsoft.com/en-us/dotnet/api/system.datetime.minvalue) is returned.

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
If `inputDate` is

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
If the `inputDate` could not be parsed into a [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime) object

---

[`< Back`](./)
