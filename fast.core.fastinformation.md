[`< Back`](./)

---

# fastInformation

Namespace: FAST.Core

Provides information about the current FAST.Core version

```csharp
public static class fastInformation
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [fastInformation](./fast.core.fastinformation)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Fields

### **versionString**

The version, format is: n.yyyy.mm.dd
 where: n is the major version 
 yyyy is the year of the minor version
 mm is the month of the minor version
 dd is the date of the minor version

```csharp
public static string versionString;
```

### **currentMajorVersion**

Current major version

```csharp
public static int currentMajorVersion;
```

## Properties

### **vesionString**

#### Caution

Use versionString property instead

---

```csharp
public static string vesionString { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **about()**

The about string of the FAST.Core libraries

```csharp
public static string about()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **toVersion(Int32, Int32, Int32, Int32)**

Build a version string

```csharp
public static string toVersion(int majorNumber, int year, int month, int day)
```

#### Parameters

`majorNumber` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Major Version Number

`year` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Year of the version

`month` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Month of the version

`day` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Day of the version

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Version string

### **appCurrentVersion()**

Current version of the application

```csharp
public static string appCurrentVersion()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
