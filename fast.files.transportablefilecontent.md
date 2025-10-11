[`< Back`](./)

---

# transportableFileContent

Namespace: FAST.Files

```csharp
public class transportableFileContent
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [transportableFileContent](./fast.files.transportablefilecontent)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Fields

### **tag_string**

```csharp
public string tag_string;
```

### **content**

```csharp
public Byte[] content;
```

## Properties

### **filePath**

```csharp
public string filePath { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **encryptionOnPersistent**

```csharp
public bool encryptionOnPersistent { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **transportableFileContent()**

```csharp
public transportableFileContent()
```

### **transportableFileContent(String)**

```csharp
public transportableFileContent(string filePath)
```

#### Parameters

`filePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **checkInFile()**

```csharp
public void checkInFile()
```

### **checkOutFile()**

```csharp
public void checkOutFile()
```

### **isCheckedOut()**

```csharp
public bool isCheckedOut()
```

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isCheckedOutByOtherUser(String&)**

```csharp
public bool isCheckedOutByOtherUser(String& lockerUserName)
```

#### Parameters

`lockerUserName` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **getTimeSequenceFileName(String, String, Boolean, Boolean)**

```csharp
public string getTimeSequenceFileName(string inFolderPath, string fileNameSuffix, bool createDateFolder, bool allocateFileName)
```

#### Parameters

`inFolderPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`fileNameSuffix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`createDateFolder` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`allocateFileName` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **setFilePath(String, String)**

```csharp
public void setFilePath(string fileDirectoryPath, string fileName)
```

#### Parameters

`fileDirectoryPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **loadContent(String, Boolean)**

```csharp
public void loadContent(string filePath, bool checkOutifPossible)
```

#### Parameters

`filePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`checkOutifPossible` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **saveContentTo(String)**

```csharp
public void saveContentTo(string fileName)
```

#### Parameters

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **saveToTemp()**

```csharp
public string saveToTemp()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
