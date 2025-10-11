[`< Back`](./)

---

# commandLineArguments

Namespace: FAST.Core

Parse command line arguments into key/value pairs.

```csharp
public class commandLineArguments
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [commandLineArguments](./fast.core.commandlinearguments)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Fields

### **values**

Key/Value pairs of command line arguments.

```csharp
public variablesContainer values;
```

## Properties

### **commandLineArgumentsList**

List of command line arguments.

```csharp
public List<string> commandLineArgumentsList { get; }
```

#### Property Value

[List&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

## Constructors

### **commandLineArguments(String[], Boolean)**

Parse command line arguments into key/value pairs.

```csharp
public commandLineArguments(String[] args, bool bypassArgument0)
```

#### Parameters

`args` [String[]](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`bypassArgument0` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

---

[`< Back`](./)
