[`< Back`](./)

---

# fileMime

Namespace: FAST.Files

Manipulate file MIMES

```csharp
public class fileMime
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [fileMime](./fast.files.filemime)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Constructors

### **fileMime()**

```csharp
public fileMime()
```

## Methods

### **tryGetMimeByExtention(String, Boolean, String&)**

#### Caution

Replace it with: tryGetMimeByExtension()

---

```csharp
public bool tryGetMimeByExtention(string extension, bool useDefault, String& mime)
```

#### Parameters

`extension` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`useDefault` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`mime` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **tryGetMimeByExtension(String, Boolean, String&)**

Try to get the MIME by extension

```csharp
public bool tryGetMimeByExtension(string extension, bool useDefault, String& mime)
```

#### Parameters

`extension` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The extension

`useDefault` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True to use the default

`mime` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>
Out, the MIME found

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if found a MIME

---

[`< Back`](./)
