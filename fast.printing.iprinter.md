[`< Back`](./)

---

# IPrinter

Namespace: FAST.Printing

```csharp
public interface IPrinter
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Properties

### **printerName**

```csharp
public abstract string printerName { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **printToFile**

```csharp
public abstract bool printToFile { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **filePath**

```csharp
public abstract string filePath { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **fileName**

```csharp
public abstract string fileName { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **fileExtension**

```csharp
public abstract string fileExtension { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **copies**

```csharp
public abstract int copies { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

## Methods

### **setTemporaryFileName(String)**

```csharp
void setTemporaryFileName(string fileName)
```

#### Parameters

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getTemporaryFileName()**

```csharp
string getTemporaryFileName()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
