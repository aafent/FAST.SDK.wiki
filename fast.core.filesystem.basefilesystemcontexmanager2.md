[`< Back`](./)

---

# baseFileSystemContexManager2

Namespace: FAST.Core.FileSystem

#### Caution

Use baseFileSystemContextManager instead

---

```csharp
public abstract class baseFileSystemContexManager2 : baseFileSystemContextManager
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [baseFileSystemContextManager](./fast.core.filesystem.basefilesystemcontextmanager) → [baseFileSystemContexManager2](./fast.core.filesystem.basefilesystemcontexmanager2)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [ObsoleteAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.obsoleteattribute)

## Properties

### **FS**

Gets the file system manager instance.

```csharp
public IfileSystemManager FS { get; }
```

#### Property Value

[IfileSystemManager](./fast.core.filesystem.ifilesystemmanager)<br>

## Methods

### **contexSearchPattern(String, String, String)**

#### Caution

Use contextSearchPattern() instead

---

```csharp
public abstract string contexSearchPattern(string context, string setOfFiles, string pathToBrowse)
```

#### Parameters

`context` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`setOfFiles` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`pathToBrowse` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **isValidContex(String)**

#### Caution

use isValidContext() instead

---

```csharp
public bool isValidContex(string context)
```

#### Parameters

`context` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **contexHomeFolder(String)**

#### Caution

use contextHomeFolder() instead

---

```csharp
public string contexHomeFolder(string context)
```

#### Parameters

`context` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
