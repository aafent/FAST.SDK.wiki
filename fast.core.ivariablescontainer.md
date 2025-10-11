[`< Back`](./)

---

# IvariablesContainer

Namespace: FAST.Core

Elementary interface for variables containers
 Variable names are unknown to the container

```csharp
public interface IvariablesContainer
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **setAny(String, Object)**

Set a variable value

```csharp
void setAny(string variable, object value)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Variable name

`value` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
Variable value

### **getAsObject(Type, String, Boolean)**

Get a variable value as object

```csharp
object getAsObject(Type type, string variable, bool nullable)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The variable's type

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The variable name

`nullable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if the type is nullable

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The value

### **isVariable(String)**

Check if a variable exists

```csharp
bool isVariable(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The variable name

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if the variable exists

---

[`< Back`](./)
