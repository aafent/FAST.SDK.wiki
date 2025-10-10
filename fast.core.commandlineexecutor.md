[`< Back`](./index)

---

# commandLineExecutor

Namespace: FAST.Core

```csharp
public class commandLineExecutor
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [commandLineExecutor](./fast.core.commandlineexecutor)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Fields

### **shellProgramName**

```csharp
public string shellProgramName;
```

### **shellProgramArguments**

```csharp
public string shellProgramArguments;
```

### **argumentsToExecute**

```csharp
public string argumentsToExecute;
```

### **commandToExecute**

```csharp
public string commandToExecute;
```

### **stdOUT**

```csharp
public StreamReader stdOUT;
```

### **stdERR**

```csharp
public StreamReader stdERR;
```

### **stdIN**

```csharp
public StreamWriter stdIN;
```

### **exitCode**

```csharp
public int exitCode;
```

## Constructors

### **commandLineExecutor()**

```csharp
public commandLineExecutor()
```

## Methods

### **executeBatchfileWithWait(String, String)**

```csharp
public void executeBatchfileWithWait(string command, string commandArguments)
```

#### Parameters

`command` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`commandArguments` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **stdERRToString()**

```csharp
public string stdERRToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **stdOUTToString()**

```csharp
public string stdOUTToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./index)
