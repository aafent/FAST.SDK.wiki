[`< Back`](./)

---

# defaultFASTGlobals

Namespace: FAST.Core

Build-in FASTGlobals class with virtual methods.

```csharp
public class defaultFASTGlobals : IFastGlobals
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [defaultFASTGlobals](./fast.core.defaultfastglobals)<br>
Implements [IFastGlobals](./fast.core.ifastglobals)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **defaultFileVersion**

Get Only, Defines the default file version
 Property's getter is Virtual and can be overridden

```csharp
public Enum defaultFileVersion { get; }
```

#### Property Value

[Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

### **instance**

Get a static instance of the defaultFASTGlobals

```csharp
public static defaultFASTGlobals instance { get; }
```

#### Property Value

[defaultFASTGlobals](./fast.core.defaultfastglobals)<br>

## Constructors

### **defaultFASTGlobals()**

```csharp
public defaultFASTGlobals()
```

## Methods

### **folderPath(fastLocations)**

Map Location to a Real Folder Path

```csharp
public string folderPath(fastLocations location)
```

#### Parameters

`location` [fastLocations](./fast.core.fastlocations)<br>
The Build-In FASTLocation Enumeration

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String, the Real Folder Path

### **folderPath(Enum)**

Map Location to a Real Folder Path

```csharp
public string folderPath(Enum location)
```

#### Parameters

`location` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>
The Location Enumeration

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String, the Real Folder Path

### **filePath(Enum, Enum, String, String)**

A mapping between Locations, Versioned Files and Real File Paths
 Method is Virtual and can be overridden

```csharp
public string filePath(Enum location, Enum version, string fileName, string fileNameSuffix)
```

#### Parameters

`location` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>
The Location Enumeration

`version` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>
The Version Enumeration

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The File Name

`fileNameSuffix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A file suffix, will be added to the file name after the version specific file name part

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String, The Real File Path

### **filePath(Enum, Enum)**

A mapping between Versioned Files and Real File Paths
 Method is Virtual and can be overridden

```csharp
public string filePath(Enum file, Enum version)
```

#### Parameters

`file` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>
The File Enumeration

`version` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>
The Version Enumeration

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String, The Real File Path

### **folderPathToVariables(Type, String, variablesContainer)**

Returns a VariablesBuffer containing the Locations as variables.
 The variable name is the item in the locations enumeration, the value is the folder path.

```csharp
public variablesContainer folderPathToVariables(Type locationsEnumeration, string variablePrefix, variablesContainer variables)
```

#### Parameters

`locationsEnumeration` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The Locations Enumeration

`variablePrefix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Optional, A prefix to the variable names.

`variables` [variablesContainer](./fast.core.variablescontainer)<br>
Optional, a variablesBuffer to populate the variables

#### Returns

[variablesContainer](./fast.core.variablescontainer)<br>
variablesBuffer with the locations as variables

### **filePathToVariables(Type, Enum, String, variablesContainer)**

Returns a VariablesBuffer containing the Files Enumeration as variables.
 The variable name is the item in the locations enumeration, the value is the file path.

```csharp
public variablesContainer filePathToVariables(Type filesEnumeration, Enum version, string variablePrefix, variablesContainer variables)
```

#### Parameters

`filesEnumeration` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The Files Enumeration

`version` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>
The file Version Enumeration

`variablePrefix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Optional, A prefix to the variable names.

`variables` [variablesContainer](./fast.core.variablescontainer)<br>
Optional, a variablesBuffer to populate the variables

#### Returns

[variablesContainer](./fast.core.variablescontainer)<br>
variablesBuffer with the locations as variables

---

[`< Back`](./)
