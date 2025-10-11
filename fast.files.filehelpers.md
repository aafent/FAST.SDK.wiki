[`< Back`](./)

---

# fileHelpers

Namespace: FAST.Files

```csharp
public class fileHelpers
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [fileHelpers](./fast.files.filehelpers)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Constructors

### **fileHelpers()**

```csharp
public fileHelpers()
```

## Methods

### **setFileSecurity(String, String, FileSystemRights, AccessControlType)**

```csharp
public void setFileSecurity(string fileName, string account, FileSystemRights rights, AccessControlType controlType)
```

#### Parameters

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`account` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`rights` [FileSystemRights](./fast.files.filesystemrights)<br>

`controlType` [AccessControlType](./fast.files.accesscontroltype)<br>

### **setFullAccess(String)**

```csharp
public void setFullAccess(string fileName)
```

#### Parameters

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **streamToFile(Stream, String)**

Copy any Stream to a file

```csharp
public static void streamToFile(Stream anyStream, string filePath)
```

#### Parameters

`anyStream` [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)<br>
Any stream

`filePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The destination file path

### **memoryStreamToFile(MemoryStream, String)**

#### Caution

use streamToFile() instand of memoryStreamToFile()

---

```csharp
public static void memoryStreamToFile(MemoryStream memoryStream, string filePath)
```

#### Parameters

`memoryStream` [MemoryStream](https://docs.microsoft.com/en-us/dotnet/api/system.io.memorystream)<br>

`filePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **fileToMemoryStream(String, MemoryStream)**

```csharp
public static void fileToMemoryStream(string filePath, MemoryStream memoryStream)
```

#### Parameters

`filePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`memoryStream` [MemoryStream](https://docs.microsoft.com/en-us/dotnet/api/system.io.memorystream)<br>

### **copyStream(Stream, Stream)**

Copies the contents of input to output. Doesn't close either stream.

```csharp
public static void copyStream(Stream input, Stream output)
```

#### Parameters

`input` [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)<br>

`output` [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)<br>

### **createEmptyFile(String)**

```csharp
public static void createEmptyFile(string filePath)
```

#### Parameters

`filePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getEncoding(String)**

Determines a text file's encoding by analyzing its byte order mark (BOM).
 Defaults to ASCII when detection of the text file's endianness fails.

```csharp
public static Encoding getEncoding(string filename)
```

#### Parameters

`filename` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The text file to analyze.

#### Returns

[Encoding](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding)<br>
The detected encoding.

### **backwardSeekToBeginOfLine(FileStream, Int32, Int32&)**

Backwards seek to a begin of line. From the current point of the file (current seek), moves backward to the begin of the 
 line indicating the 'numberOfLine' argument.

```csharp
public static long backwardSeekToBeginOfLine(FileStream stream, int numberOfLine, Int32& linesCanRead)
```

#### Parameters

`stream` [FileStream](https://docs.microsoft.com/en-us/dotnet/api/system.io.filestream)<br>

`numberOfLine` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`linesCanRead` [Int32&](https://docs.microsoft.com/en-us/dotnet/api/system.int32&)<br>

#### Returns

[Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
The new file position (seek)

### **move(String, String, Boolean)**

```csharp
public static void move(string sourceFileName, string destFileName, bool overrideIfExists)
```

#### Parameters

`sourceFileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`destFileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`overrideIfExists` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **tryToRemoveStartingPath(String, String, String&)**

```csharp
public static bool tryToRemoveStartingPath(string inputPath, string startingPath, String& endingPath)
```

#### Parameters

`inputPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`startingPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`endingPath` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **trimPathSeperators(String)**

```csharp
public static string trimPathSeperators(string inputPath)
```

#### Parameters

`inputPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **md5(String, Boolean)**

```csharp
public static string md5(string filePath, bool standardFormat)
```

#### Parameters

`filePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`standardFormat` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **md5(Stream, Boolean)**

```csharp
public static string md5(Stream inputStream, bool standardFormat)
```

#### Parameters

`inputStream` [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)<br>

`standardFormat` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
