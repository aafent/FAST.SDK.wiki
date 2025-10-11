[`< Back`](./)

---

# baseFileSystemContextManager

Namespace: FAST.Core.FileSystem

Base class to manage file system contexts, providing methods to interact with different file system entities.

```csharp
public abstract class baseFileSystemContextManager
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [baseFileSystemContextManager](./fast.core.filesystem.basefilesystemcontextmanager)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **FS**

Gets the file system manager instance.

```csharp
public IfileSystemManager FS { get; }
```

#### Property Value

[IfileSystemManager](./fast.core.filesystem.ifilesystemmanager)<br>

## Methods

### **contextForLibraries(Boolean)**

Retrieves the context for libraries.

```csharp
public abstract IEnumerable<IfileSystemEntityModel> contextForLibraries(bool getAllLibraries)
```

#### Parameters

`getAllLibraries` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True to return all the libraries

#### Returns

[IEnumerable&lt;IfileSystemEntityModel&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
Collection of library entities

### **contextSearchPattern(String, String, String)**

Generates a search pattern based on the provided context, set of files, and path to browse.

```csharp
public abstract string contextSearchPattern(string context, string setOfFiles, string pathToBrowse)
```

#### Parameters

`context` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The context

`setOfFiles` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Which set of files

`pathToBrowse` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The path to browse

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **isValidContext(String)**

Checks if the provided context is valid.

```csharp
public bool isValidContext(string context)
```

#### Parameters

`context` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The context

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **contextHomeFolder(String)**

Retrieves the home folder associated with the given context.

```csharp
public string contextHomeFolder(string context)
```

#### Parameters

`context` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The context

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
