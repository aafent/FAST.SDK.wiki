[`< Back`](./)

---

# defaultFASTGlobalsAbstract

Namespace: FAST.Core

The abstract version of the defaultFASTGlobals class

```csharp
public abstract class defaultFASTGlobalsAbstract : defaultFASTGlobals, IFastGlobals, FAST.Core.Interfaces.IFastGlobalsHomeFolder
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [defaultFASTGlobals](./fast.core.defaultfastglobals) → [defaultFASTGlobalsAbstract](./fast.core.defaultfastglobalsabstract)<br>
Implements [IFastGlobals](./fast.core.ifastglobals), [IFastGlobalsHomeFolder](./fast.core.interfaces.ifastglobalshomefolder)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **defaultFileVersion**

Get Only, Defines the default file version
 Property's getter is Virtual and can be overridden 
 Default value is fastFileVersions.official

```csharp
public Enum defaultFileVersion { get; }
```

#### Property Value

[Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

### **homeFolder**

The home folder of the application

```csharp
public abstract string homeFolder { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **folderPath(fastLocations)**

```csharp
public abstract string folderPath(fastLocations location)
```

#### Parameters

`location` [fastLocations](./fast.core.fastlocations)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **folderPath(Enum)**

```csharp
public abstract string folderPath(Enum location)
```

#### Parameters

`location` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **filePath(Enum, Enum, String, String)**

```csharp
public abstract string filePath(Enum location, Enum version, string fileName, string fileNameSuffix)
```

#### Parameters

`location` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

`version` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`fileNameSuffix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **filePath(Enum, Enum)**

```csharp
public abstract string filePath(Enum file, Enum version)
```

#### Parameters

`file` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

`version` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
