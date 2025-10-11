[`< Back`](./)

---

# defaultFASTGlobalsVer2Abstract

Namespace: FAST.Core

The abstract version of the defaultFASTGlobals (Ver2) class

```csharp
public abstract class defaultFASTGlobalsVer2Abstract : defaultFASTGlobalsAbstract, IFastGlobals, FAST.Core.Interfaces.IFastGlobalsHomeFolder, IFastGlobalsVer2
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [defaultFASTGlobals](./fast.core.defaultfastglobals) → [defaultFASTGlobalsAbstract](./fast.core.defaultfastglobalsabstract) → [defaultFASTGlobalsVer2Abstract](./fast.core.defaultfastglobalsver2abstract)<br>
Implements [IFastGlobals](./fast.core.ifastglobals), [IFastGlobalsHomeFolder](./fast.core.interfaces.ifastglobalshomefolder), [IFastGlobalsVer2](./fast.core.ifastglobalsver2)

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

### **folderRelativePath(Enum)**

A Mapping between the Location and a Folder Relative Path

```csharp
public abstract string folderRelativePath(Enum location)
```

#### Parameters

`location` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>
The Location Enumeration

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String, The Relative Real Path of a Folder

---

[`< Back`](./)
