[`< Back`](./)

---

# variablesAndAttributes

Namespace: FAST.Strings

parser for parsing expressions containing variables with assignments and attributes

```csharp
public class variablesAndAttributes : FAST.Core.IcopyTo`1[[FAST.Strings.variablesAndAttributes, FAST.MinimalSDK, Version=1.0.1.0, Culture=neutral, PublicKeyToken=null]], System.ICloneable
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [variablesAndAttributes](./fast.strings.variablesandattributes)<br>
Implements [IcopyTo&lt;variablesAndAttributes&gt;](./fast.core.icopyto-1), [ICloneable](https://docs.microsoft.com/en-us/dotnet/api/system.icloneable)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [DefaultMemberAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.defaultmemberattribute)

## Fields

### **attributes**

The list of attributes

```csharp
public List<string> attributes;
```

### **assignments**

The list of assignments

```csharp
public List<stringsPair> assignments;
```

### **variablesNeedsQuotes**

The list of variables are needing quotes

```csharp
public List<string> variablesNeedsQuotes;
```

## Properties

### **Item**

```csharp
public string Item { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **variablesAndAttributes()**

Empty constructor

```csharp
public variablesAndAttributes()
```

### **variablesAndAttributes(variablesAndAttributes)**

Contructor with initial values taken from other variablesAndAttributes object

```csharp
public variablesAndAttributes(variablesAndAttributes cloneFromValues)
```

#### Parameters

`cloneFromValues` [variablesAndAttributes](./fast.strings.variablesandattributes)<br>

## Methods

### **removeAssignment(String)**

Remove an existing assignment

```csharp
public void removeAssignment(string variableName)
```

#### Parameters

`variableName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Variable name to remove

### **isAssignment(String)**

Check if a variable name is an assignment

```csharp
public bool isAssignment(string variableName)
```

#### Parameters

`variableName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **addAssignment(String, String, Boolean)**

Add an assignment to the existing asssignments

```csharp
public void addAssignment(string variableName, string value, bool needQuotes)
```

#### Parameters

`variableName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Name of the variable

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Value of the variable

`needQuotes` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if the value need quotes

### **setAssignmentValue(String, String)**

Set the value for an assignment

```csharp
public void setAssignmentValue(string variableName, string value)
```

#### Parameters

`variableName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The variable name

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The value to set

### **clear()**

Reset the object, clear all the asiignments and attributes

```csharp
public void clear()
```

### **copyTo(variablesAndAttributes, Boolean)**

Copy current assignments and attributes to another variablesAndAttributes object

```csharp
public void copyTo(variablesAndAttributes dest, bool doMerge)
```

#### Parameters

`dest` [variablesAndAttributes](./fast.strings.variablesandattributes)<br>
The variablesAndAttributes object to receive the current assignments and attributes

`doMerge` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if a merge will performed or False if the destination will cleared before the copy

### **copyTo(IvariablesContainer)**

Copy current assignments and attributes to a variables container

```csharp
public void copyTo(IvariablesContainer dest)
```

#### Parameters

`dest` [IvariablesContainer](./fast.core.ivariablescontainer)<br>

### **copyAssignmentsFrom(IEnumerable&lt;FastKeyValuePair&lt;String, String&gt;&gt;)**

Get (copy) assignments from a collection of FastKeyValuePair

```csharp
public void copyAssignmentsFrom(IEnumerable<FastKeyValuePair<string, string>> keyValues)
```

#### Parameters

`keyValues` [IEnumerable&lt;FastKeyValuePair&lt;String, String&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **copyAssignmentsFrom(IEnumerable&lt;Tuple&lt;String, String&gt;&gt;)**

Get (copy) assignments from a collection of Tuples with 2 strings the key and the value

```csharp
public void copyAssignmentsFrom(IEnumerable<Tuple<string, string>> keyValues)
```

#### Parameters

`keyValues` [IEnumerable&lt;Tuple&lt;String, String&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
The tuple with the key and the value

### **Clone()**

Clone the object to another instance

```csharp
public object Clone()
```

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **getAssignmentsAsKeyValuePairCollection()**

return the assignments as a collection of FastKeyValuePair

```csharp
public IEnumerable<FastKeyValuePair<string, string>> getAssignmentsAsKeyValuePairCollection()
```

#### Returns

[IEnumerable&lt;FastKeyValuePair&lt;String, String&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

---

[`< Back`](./)
