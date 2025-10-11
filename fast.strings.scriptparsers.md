[`< Back`](./)

---

# scriptParsers

Namespace: FAST.Strings

Static parsers

```csharp
public static class scriptParsers
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [scriptParsers](./fast.strings.scriptparsers)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **testing_parsers(String)**

```csharp
public static void testing_parsers(string input)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **parseForVariablesAndAttributes(String, stringsPair, variablesContainer)**

Parse an expression and populate a variablesBuffer with the result assignments

```csharp
public static void parseForVariablesAndAttributes(string input, stringsPair quotes, variablesContainer results)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The input expression

`quotes` [stringsPair](./fast.strings.stringspair)<br>
The quotes pair (open,close)

`results` [variablesContainer](./fast.core.variablescontainer)<br>
The variables buffer result

### **parseForVariablesAndAttributes(String, variablesContainer)**

Parse an expression and populate a variablesBuffer with the result assignments

```csharp
public static void parseForVariablesAndAttributes(string input, variablesContainer results)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The input expression

`results` [variablesContainer](./fast.core.variablescontainer)<br>
The variables buffer result

### **parseForVariablesAndAttributes(String, stringsPair, variablesAndAttributes)**

Parse an expression and populate a variablesAndAttributes with the result assignments

```csharp
public static void parseForVariablesAndAttributes(string input, stringsPair quotes, variablesAndAttributes results)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The input expression

`quotes` [stringsPair](./fast.strings.stringspair)<br>
The quotes pair (open,close)

`results` [variablesAndAttributes](./fast.strings.variablesandattributes)<br>
The variablesAndAttributes result

### **parseForVariablesAndAttributes(String, variablesAndAttributes)**

Parse an expression and populate a variablesAndAttributes with the result assignments

```csharp
public static void parseForVariablesAndAttributes(string input, variablesAndAttributes results)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The input expression

`results` [variablesAndAttributes](./fast.strings.variablesandattributes)<br>
The variablesAndAttributes result

### **toVariables(variablesAndAttributes, IvariablesContainer)**

Convert a variablesAndAttributes object to IvariablesContainer object
 The interface IvariablesContainer does not contain the information regarding the quotes
 To include the quotes information, use a stringReplacer type of variables container

```csharp
public static void toVariables(variablesAndAttributes varAttr, IvariablesContainer variables)
```

#### Parameters

`varAttr` [variablesAndAttributes](./fast.strings.variablesandattributes)<br>
The input objectr

`variables` [IvariablesContainer](./fast.core.ivariablescontainer)<br>
The output object

### **toVariables(variablesAndAttributes, stringReplacer)**

Convert a variablesAndAttributes object to stringReplacer object
 Will include the assignments and the quotes information

```csharp
public static void toVariables(variablesAndAttributes varAttr, stringReplacer variables)
```

#### Parameters

`varAttr` [variablesAndAttributes](./fast.strings.variablesandattributes)<br>
The input objectr

`variables` [stringReplacer](./fast.strings.stringreplacer)<br>
The output object

---

[`< Back`](./)
