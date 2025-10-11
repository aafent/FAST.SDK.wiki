[`< Back`](./)

---

# IFastGlobals

Namespace: FAST.Core

Interface for a FASTGlobals class. 
 Indicates that the class is the FASTGlobals class

```csharp
public interface IFastGlobals
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Properties

### **defaultFileVersion**

Get Only, Defines the default file version

```csharp
public abstract Enum defaultFileVersion { get; }
```

#### Property Value

[Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

## Methods

### **folderPath(Enum)**

A mapping between Locations and Real Folder Paths

```csharp
string folderPath(Enum location)
```

#### Parameters

`location` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>
The Location Enumeration

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String, a real Folder Path

### **filePath(Enum, Enum, String, String)**

A mapping between Locations, Versioned Files and Real File Paths

```csharp
string filePath(Enum location, Enum version, string fileName, string fileNameSuffix)
```

#### Parameters

`location` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>
The location enumeration

`version` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>
The version enumeration

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The File Name

`fileNameSuffix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A file suffix, will be added to the file name after the version specific file name part

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string, A real file path

### **filePath(Enum, Enum)**

A mapping between Versioned Files and Real File Paths

```csharp
string filePath(Enum file, Enum version)
```

#### Parameters

`file` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>
The File enumeration

`version` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>
The Version enumeration

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string, A real file path

---

[`< Back`](./)
