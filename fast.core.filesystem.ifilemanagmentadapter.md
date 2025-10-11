[`< Back`](./)

---

# IfileManagmentAdapter

Namespace: FAST.Core.FileSystem

Interface for file management operations such as browsing, creating, renaming, deleting, and copying files and folders.

```csharp
public interface IfileManagmentAdapter : FAST.Core.Models.IerrorCarrier, FAST.Core.Models.IerrorQuestion, FAST.Core.Models.ImultiErrorCarrier
```

Implements [IerrorCarrier](./fast.core.models.ierrorcarrier), [IerrorQuestion](./fast.core.models.ierrorquestion), [ImultiErrorCarrier](./fast.core.models.imultierrorcarrier)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **browseFolder(String, String)**

Browse a folder and return its contents based on the specified pattern.

```csharp
IEnumerable<IfileSystemEntityModel> browseFolder(string folderPath, string browsePattern)
```

#### Parameters

`folderPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Path to the folder

`browsePattern` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Files pattern to browse

#### Returns

[IEnumerable&lt;IfileSystemEntityModel&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **createFolder(String, String)**

Create a new folder in the specified path.

```csharp
void createFolder(string folderPath, string newFolderName)
```

#### Parameters

`folderPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`newFolderName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **renameFileOrFolder(String, String)**

Rename a file or folder to a new name.

```csharp
void renameFileOrFolder(string itemPathToRename, string newName)
```

#### Parameters

`itemPathToRename` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`newName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **deleteFileOrFolder(String)**

Delete a file or folder at the specified path.

```csharp
void deleteFileOrFolder(string itemPathToDelete)
```

#### Parameters

`itemPathToDelete` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **copyFileToMemoryStreamAsync(String, MemoryStream)**

Copy a file from the source path to the destination path.

```csharp
Task copyFileToMemoryStreamAsync(string filePathToDownload, MemoryStream memoryStream)
```

#### Parameters

`filePathToDownload` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`memoryStream` [MemoryStream](https://docs.microsoft.com/en-us/dotnet/api/system.io.memorystream)<br>

#### Returns

[Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task)<br>

### **getFileStream(String, String)**

Get a file stream for the specified destination folder and untrusted file name.

```csharp
FileStream getFileStream(string destinationFolderPath, string untrustedFileName)
```

#### Parameters

`destinationFolderPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`untrustedFileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[FileStream](https://docs.microsoft.com/en-us/dotnet/api/system.io.filestream)<br>

---

[`< Back`](./)
