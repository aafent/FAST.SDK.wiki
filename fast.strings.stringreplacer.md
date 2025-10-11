[`< Back`](./)

---

# stringReplacer

Namespace: FAST.Strings

```csharp
public class stringReplacer : FAST.Core.variablesContainer, FAST.Core.IvariablesContainer, FAST.Core.InamedVariablesContainer
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [variablesContainer](./fast.core.variablescontainer) → [stringReplacer](./fast.strings.stringreplacer)<br>
Implements [IvariablesContainer](./fast.core.ivariablescontainer), [InamedVariablesContainer](./fast.core.inamedvariablescontainer)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), XmlRootAttribute

## Fields

### **variablesNeedQuotes**

```csharp
public List<string> variablesNeedQuotes;
```

### **addQuotesToValue**

```csharp
public bool addQuotesToValue;
```

### **buffers**

```csharp
public List<string> buffers;
```

### **variables**

The internal list of variables

```csharp
public List<stringsPair> variables;
```

## Properties

### **enableVariableUsed**

```csharp
public bool enableVariableUsed { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **variablesUsed**

```csharp
public List<string> variablesUsed { get; private set; }
```

#### Property Value

[List&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

### **wasQuotableType**

Indicates if the last set variable was of a quotable type (string, datetime)

```csharp
public bool wasQuotableType { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **stringReplacer()**

No arguments constructor

```csharp
public stringReplacer()
```

### **stringReplacer(variablesContainer)**

Constructor taking variables from another container
 add 13/1/2020

```csharp
public stringReplacer(variablesContainer copyFrom)
```

#### Parameters

`copyFrom` [variablesContainer](./fast.core.variablescontainer)<br>

### **stringReplacer(stringReplacer)**

Constructor taking variables from another string replacer
 add 13/1/2020

```csharp
public stringReplacer(stringReplacer copyFrom)
```

#### Parameters

`copyFrom` [stringReplacer](./fast.strings.stringreplacer)<br>

### **stringReplacer(String)**

Construct by taking the string template

```csharp
public stringReplacer(string template)
```

#### Parameters

`template` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **stringReplacer(InamedVariablesContainer)**

Construct by copying variables from a container

```csharp
public stringReplacer(InamedVariablesContainer vars)
```

#### Parameters

`vars` [InamedVariablesContainer](./fast.core.inamedvariablescontainer)<br>

### **stringReplacer(IEnumerable&lt;FastKeyValuePair&lt;String, String&gt;&gt;)**

Construct by using a key value pair of strings as name and value

```csharp
public stringReplacer(IEnumerable<FastKeyValuePair<string, string>> variables)
```

#### Parameters

`variables` [IEnumerable&lt;FastKeyValuePair&lt;String, String&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
Enumerable key value pair of strings

## Methods

### **reset()**

```csharp
public void reset()
```

### **clearBuffers()**

```csharp
public void clearBuffers()
```

### **clearNamedTemplates()**

```csharp
public void clearNamedTemplates()
```

### **replace(String)**

```csharp
public string replace(string input)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **replace()**

```csharp
public string replace()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **replace(Int32)**

```csharp
public string replace(int numberOfIterations)
```

#### Parameters

`numberOfIterations` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **replace&lt;T&gt;(T)**

```csharp
public void replace<T>(T objectToPopulate)
```

#### Type Parameters

`T`<br>

#### Parameters

`objectToPopulate` T<br>

### **reformat(String)**

```csharp
public string reformat(string text)
```

#### Parameters

`text` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **reformat()**

```csharp
public string reformat()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **setTemplate(String, Boolean)**

```csharp
public void setTemplate(string template, bool triggerTemplateChangedEvent)
```

#### Parameters

`template` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`triggerTemplateChangedEvent` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **addTemplate(String, String, Boolean)**

```csharp
public void addTemplate(string templateName, string template, bool activate)
```

#### Parameters

`templateName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`template` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`activate` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **addTemplate(Enum, String, Boolean)**

```csharp
public void addTemplate(Enum templateName, string template, bool activate)
```

#### Parameters

`templateName` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

`template` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`activate` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **addTemplate(Int32, String, Boolean)**

```csharp
public void addTemplate(int templateNumber, string template, bool activate)
```

#### Parameters

`templateNumber` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`template` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`activate` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **activateTemplate(String)**

```csharp
public void activateTemplate(string templateName)
```

#### Parameters

`templateName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **activateTemplate(Enum)**

```csharp
public void activateTemplate(Enum templateName)
```

#### Parameters

`templateName` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

### **activateTemplate(Int32)**

```csharp
public void activateTemplate(int templateNumber)
```

#### Parameters

`templateNumber` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **isTemplate(String)**

```csharp
public bool isTemplate(string templateName)
```

#### Parameters

`templateName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isTemplate(Enum)**

```csharp
public bool isTemplate(Enum templateName)
```

#### Parameters

`templateName` [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isTemplate(Int32)**

```csharp
public bool isTemplate(int templateNumber)
```

#### Parameters

`templateNumber` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **declareQuotable(String)**

```csharp
public void declareQuotable(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **undeclareQuotable(String)**

```csharp
public void undeclareQuotable(string variable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **set(String, String, Boolean)**

```csharp
public void set(string variable, string value, bool delcareAsQuotable)
```

#### Parameters

`variable` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`delcareAsQuotable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **addToBuffer(String)**

```csharp
public void addToBuffer(string input)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **addToBuffer()**

```csharp
public void addToBuffer()
```

### **substitute(String)**

```csharp
public string substitute(string commandsSyntax)
```

#### Parameters

`commandsSyntax` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **substitute(String, String)**

```csharp
public string substitute(string commandsSyntax, string input)
```

#### Parameters

`commandsSyntax` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
