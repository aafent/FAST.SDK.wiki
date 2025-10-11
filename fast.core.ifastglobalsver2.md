[`< Back`](./)

---

# IFastGlobalsVer2

Namespace: FAST.Core

Interface to the Version2 of the FASTGlobals class implementation

```csharp
public interface IFastGlobalsVer2 : IFastGlobals, FAST.Core.Interfaces.IFastGlobalsHomeFolder
```

Implements [IFastGlobals](./fast.core.ifastglobals), [IFastGlobalsHomeFolder](./fast.core.interfaces.ifastglobalshomefolder)

## Methods

### **folderRelativePath(Enum)**

A Mapping between the Location and a Folder Relative Path

```csharp
string folderRelativePath(Enum location)
```

#### Parameters

`location` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>
The Location Enumeration

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String, The Relative Real Path of a Folder

---

[`< Back`](./)
