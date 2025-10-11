[`< Back`](./)

---

# IfileSystemManager

Namespace: FAST.Core.FileSystem

Interface for managing file system operations.

```csharp
public interface IfileSystemManager
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **applicationPathToRealPath(String)**

```csharp
string applicationPathToRealPath(string applicationPath)
```

#### Parameters

`applicationPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **copyFileToMemoryStreamAsync(String, MemoryStream)**

```csharp
Task copyFileToMemoryStreamAsync(string filePath, MemoryStream memoryStream)
```

#### Parameters

`filePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`memoryStream` [MemoryStream](https://docs.microsoft.com/en-us/dotnet/api/system.io.memorystream)<br>

#### Returns

[Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task)<br>

### **createFolder(String, String)**

```csharp
fsCommandStatus createFolder(string destinationFolder, string newFolderName)
```

#### Parameters

`destinationFolder` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`newFolderName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[fsCommandStatus](./fast.core.filesystem.fscommandstatus)<br>

### **deleteFile(String, String)**

```csharp
fsCommandStatus deleteFile(string destinationFolder, string fileName)
```

#### Parameters

`destinationFolder` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[fsCommandStatus](./fast.core.filesystem.fscommandstatus)<br>

### **deleteFileOrFolder(String, String)**

```csharp
fsCommandStatus deleteFileOrFolder(string destinationFolder, string pathToNameForDelete)
```

#### Parameters

`destinationFolder` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`pathToNameForDelete` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[fsCommandStatus](./fast.core.filesystem.fscommandstatus)<br>

### **deleteFolder(String, String)**

```csharp
fsCommandStatus deleteFolder(string destinationFolder, string folderName)
```

#### Parameters

`destinationFolder` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`folderName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[fsCommandStatus](./fast.core.filesystem.fscommandstatus)<br>

### **fileExists(String)**

```csharp
bool fileExists(string pathToFile)
```

#### Parameters

`pathToFile` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **folderExists(String)**

```csharp
bool folderExists(string pathToFolder)
```

#### Parameters

`pathToFolder` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **getFilesList(String, String, String)**

```csharp
IEnumerable<IfileSystemEntityModel> getFilesList(string homePath, string pathToBrowse, string searchPattern)
```

#### Parameters

`homePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`pathToBrowse` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`searchPattern` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IEnumerable&lt;IfileSystemEntityModel&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **getFilesTree(String, String, String)**

```csharp
IEnumerable<IfileSystemEntityModel> getFilesTree(string homePath, string pathToBrowse, string searchPattern)
```

#### Parameters

`homePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`pathToBrowse` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`searchPattern` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IEnumerable&lt;IfileSystemEntityModel&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **getFileStream(String, FileMode)**

```csharp
FileStream getFileStream(string pathToFile, FileMode fileMode)
```

#### Parameters

`pathToFile` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`fileMode` [FileMode](https://docs.microsoft.com/en-us/dotnet/api/system.io.filemode)<br>

#### Returns

[FileStream](https://docs.microsoft.com/en-us/dotnet/api/system.io.filestream)<br>

### **isOk(fsCommandStatus, IerrorCarrier)**

```csharp
bool isOk(fsCommandStatus statusCode, IerrorCarrier error)
```

#### Parameters

`statusCode` [fsCommandStatus](./fast.core.filesystem.fscommandstatus)<br>

`error` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **pathCombine(String[])**

```csharp
string pathCombine(String[] paths)
```

#### Parameters

`paths` [String[]](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **readTextFilePartial(String, StringBuilder, Int64, Int32, Boolean, Boolean)**

```csharp
long readTextFilePartial(string pathToTextFile, StringBuilder textContent, long pointToFetchFrom, int maxLines, bool useAppendLine, bool readBackward)
```

#### Parameters

`pathToTextFile` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`textContent` [StringBuilder](https://docs.microsoft.com/en-us/dotnet/api/system.text.stringbuilder)<br>

`pointToFetchFrom` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>

`maxLines` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`useAppendLine` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`readBackward` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>

### **readTextFromFile(String, String, String&)**

```csharp
fsCommandStatus readTextFromFile(string destinationFolder, string fileName, String& fileContent)
```

#### Parameters

`destinationFolder` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`fileContent` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

#### Returns

[fsCommandStatus](./fast.core.filesystem.fscommandstatus)<br>

### **renameFile(String, String)**

```csharp
fsCommandStatus renameFile(string pathToFile, string newName)
```

#### Parameters

`pathToFile` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`newName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[fsCommandStatus](./fast.core.filesystem.fscommandstatus)<br>

### **renameFileOrFolder(String, String)**

```csharp
fsCommandStatus renameFileOrFolder(string pathToFilerOrFolder, string newName)
```

#### Parameters

`pathToFilerOrFolder` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`newName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[fsCommandStatus](./fast.core.filesystem.fscommandstatus)<br>

### **renameFolder(String, String)**

```csharp
fsCommandStatus renameFolder(string pathToFolder, string newName)
```

#### Parameters

`pathToFolder` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`newName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[fsCommandStatus](./fast.core.filesystem.fscommandstatus)<br>

### **writeToTextFile(String, String, String, Boolean)**

```csharp
fsCommandStatus writeToTextFile(string destinationFolder, string fileName, string fileContent, bool overrideIfExists)
```

#### Parameters

`destinationFolder` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`fileContent` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`overrideIfExists` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[fsCommandStatus](./fast.core.filesystem.fscommandstatus)<br>

---

[`< Back`](./)
