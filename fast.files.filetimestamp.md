[`< Back`](./)

---

# fileTimeStamp

Namespace: FAST.Files

```csharp
public class fileTimeStamp
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [fileTimeStamp](./fast.files.filetimestamp)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Constructors

### **fileTimeStamp()**

```csharp
public fileTimeStamp()
```

## Methods

### **setOnceSpecificCurrentDateTime(DateTime)**

```csharp
public void setOnceSpecificCurrentDateTime(DateTime specificCurretDateTime)
```

#### Parameters

`specificCurretDateTime` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **timestamps(String&, String&)**

```csharp
public void timestamps(String& dateStamp, String& datetimeStamp)
```

#### Parameters

`dateStamp` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`datetimeStamp` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

### **getTimeSequenceFileName(String, String, Boolean, Boolean, Boolean)**

```csharp
public string getTimeSequenceFileName(string inFolderPath, string fileNameSuffix, bool createDateFolder, bool allocateFileName, bool addDateFolderToThePath)
```

#### Parameters

`inFolderPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`fileNameSuffix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`createDateFolder` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`allocateFileName` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`addDateFolderToThePath` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getInMemoryTempFileName()**

```csharp
public static string getInMemoryTempFileName()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getStampAsID()**

```csharp
public static string getStampAsID()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getStampAsID(String, String, Boolean, Boolean)**

```csharp
public static string getStampAsID(string preallocateInFolderPath, string fileNameSuffix, bool createDateFolder, bool addDateFolderToThePath)
```

#### Parameters

`preallocateInFolderPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`fileNameSuffix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`createDateFolder` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`addDateFolderToThePath` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
