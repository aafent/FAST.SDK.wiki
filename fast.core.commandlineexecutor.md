[`< Back`](./)

---

# commandLineExecutor

Namespace: FAST.Core

Executes command line programs and batch files

```csharp
public class commandLineExecutor
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [commandLineExecutor](./fast.core.commandlineexecutor)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Fields

### **shellProgramName**

The shell program to use, e.g. cmd.exe or powershell.exe

```csharp
public string shellProgramName;
```

### **shellProgramArguments**

The arguments to pass to the shell program, {command} and {arguments} will be replaced

```csharp
public string shellProgramArguments;
```

### **argumentsToExecute**

The program to execute, e.g. cmd.exe or powershell.exe

```csharp
public string argumentsToExecute;
```

### **commandToExecute**

The command to execute, e.g. a batch file name

```csharp
public string commandToExecute;
```

### **stdOUT**

The arguments to pass to the command

```csharp
public StreamReader stdOUT;
```

### **stdERR**

The standard error stream of the executed command

```csharp
public StreamReader stdERR;
```

### **stdIN**

The standard input stream of the executed command

```csharp
public StreamWriter stdIN;
```

### **exitCode**

The exit code of the executed command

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

Executes a batch file and waits for it to finish

```csharp
public void executeBatchfileWithWait(string command, string commandArguments)
```

#### Parameters

`command` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`commandArguments` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **stdERRToString()**

Reads the standard error stream to the end and returns it as a string

```csharp
public string stdERRToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **stdOUTToString()**

Reads the standard output stream to the end and returns it as a string

```csharp
public string stdOUTToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
