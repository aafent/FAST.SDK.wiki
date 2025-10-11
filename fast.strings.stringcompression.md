[`< Back`](./)

---

# stringCompression

Namespace: FAST.Strings

```csharp
public static class stringCompression
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [stringCompression](./fast.strings.stringcompression)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [toDoAttribute](./fast.core.todoattribute)

## Methods

### **compressTypeA(String)**

Compresses a string and returns a deflate compressed, Base64 encoded string.

```csharp
public static string compressTypeA(string uncompressedString)
```

#### Parameters

`uncompressedString` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String to compress

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **decompressTypeA(String)**

Decompresses a deflate compressed, Base64 encoded string and returns an uncompressed string.

```csharp
public static string decompressTypeA(string compressedString)
```

#### Parameters

`compressedString` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String to decompress.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
