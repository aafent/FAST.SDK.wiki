[`< Back`](./)

---

# loc

Namespace: FAST.Core

Localization helper class

```csharp
public class loc
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [loc](./fast.core.loc)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [DefaultMemberAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.defaultmemberattribute)

## Properties

### **resourceNameSpace**

```csharp
public static string resourceNameSpace { set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **resourceObject**

```csharp
public static string resourceObject { set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **resourceAssembly**

```csharp
public static string resourceAssembly { set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **localityID**

```csharp
public static string localityID { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **applicationLocalityID**

```csharp
public static string applicationLocalityID { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Item**

```csharp
public string Item { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **loc(String)**

```csharp
public loc(string resourceObject)
```

#### Parameters

`resourceObject` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **t(String)**

```csharp
public static string t(string name)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **t(String, String)**

```csharp
public static string t(string name, string text)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`text` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **t(Int32, String)**

```csharp
public static string t(int numericID, string text)
```

#### Parameters

`numericID` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`text` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **utcToLocaltime(DateTime)**

```csharp
public static DateTime utcToLocaltime(DateTime utcDateTime)
```

#### Parameters

`utcDateTime` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

---

[`< Back`](./)
