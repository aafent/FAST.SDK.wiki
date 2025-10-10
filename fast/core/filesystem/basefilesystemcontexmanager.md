[`< Back`](../../../)

---

# baseFileSystemContexManager

Namespace: FAST.Core.FileSystem

```csharp
public abstract class baseFileSystemContexManager
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [baseFileSystemContexManager](./fast/core/filesystem/basefilesystemcontexmanager)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **FS**

```csharp
public IfileSystemManager FS { get; }
```

#### Property Value

[IfileSystemManager](./fast/core/filesystem/ifilesystemmanager)<br>

## Methods

### **contextForLibraries(Boolean)**

```csharp
public abstract IEnumerable<IfileSystemEntityModel> contextForLibraries(bool getAllLibraries)
```

#### Parameters

`getAllLibraries` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[IEnumerable&lt;IfileSystemEntityModel&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **contexSearchPattern(String, String, String)**

```csharp
public abstract string contexSearchPattern(string contex, string setOfFiles, string pathToBrowse)
```

#### Parameters

`contex` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`setOfFiles` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`pathToBrowse` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **isValidContex(String)**

```csharp
public bool isValidContex(string contex)
```

#### Parameters

`contex` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **contexHomeFolder(String)**

```csharp
public string contexHomeFolder(string contex)
```

#### Parameters

`contex` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](../../../)
