[`< Back`](../../../)

---

# IfileManagmentAdapter

Namespace: FAST.Core.FileSystem

```csharp
public interface IfileManagmentAdapter : FAST.Core.Models.IerrorCarrier, FAST.Core.Models.IerrorQuestion, FAST.Core.Models.ImultiErrorCarrier
```

Implements [IerrorCarrier](./fast/core/models/ierrorcarrier), [IerrorQuestion](./fast/core/models/ierrorquestion), [ImultiErrorCarrier](./fast/core/models/imultierrorcarrier)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **browseFolder(String, String)**

```csharp
IEnumerable<IfileSystemEntityModel> browseFolder(string folderPath, string browsePattern)
```

#### Parameters

`folderPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`browsePattern` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IEnumerable&lt;IfileSystemEntityModel&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **createFolder(String, String)**

```csharp
void createFolder(string folderPath, string newFolderName)
```

#### Parameters

`folderPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`newFolderName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **renameFileOrFolder(String, String)**

```csharp
void renameFileOrFolder(string itemPathToRename, string newName)
```

#### Parameters

`itemPathToRename` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`newName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **deleteFileOrFolder(String)**

```csharp
void deleteFileOrFolder(string itemPathToDelete)
```

#### Parameters

`itemPathToDelete` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **copyFileToMemoryStreamAsync(String, MemoryStream)**

```csharp
Task copyFileToMemoryStreamAsync(string filePathToDownload, MemoryStream memoryStream)
```

#### Parameters

`filePathToDownload` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`memoryStream` [MemoryStream](https://docs.microsoft.com/en-us/dotnet/api/system.io.memorystream)<br>

#### Returns

[Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task)<br>

### **getFileStream(String, String)**

```csharp
FileStream getFileStream(string destinationFolderPath, string untrustedFileName)
```

#### Parameters

`destinationFolderPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`untrustedFileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[FileStream](https://docs.microsoft.com/en-us/dotnet/api/system.io.filestream)<br>

---

[`< Back`](../../../)
