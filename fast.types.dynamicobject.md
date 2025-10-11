[`< Back`](./)

---

# dynamicObject

Namespace: FAST.Types

Object for Dynamic data types manipulation

```csharp
public class dynamicObject : FAST.Core.IcopyTo`1[[FAST.Core.IvariablesContainer, FAST.MinimalSDK, Version=1.0.1.0, Culture=neutral, PublicKeyToken=null]], System.ICloneable
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [dynamicObject](./fast.types.dynamicobject)<br>
Implements [IcopyTo&lt;IvariablesContainer&gt;](./fast.core.icopyto-1), [ICloneable](https://docs.microsoft.com/en-us/dotnet/api/system.icloneable)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [DefaultMemberAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.defaultmemberattribute)

## Properties

### **Item**

```csharp
public object Item { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **underlyingObject**

The value of the underlying dynamic object

```csharp
public object underlyingObject { get; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **fieldsNeedQuotes**

Enumerable with field names that base on their datatypes, 
 they need quotes in value representation (eg. string).
 List is created once, on the first reference.
 The list if never set, or set to null, calculated using the datatype of the value,
 If set, the set collection of values is used.

```csharp
public IEnumerable<string> fieldsNeedQuotes { get; set; }
```

#### Property Value

[IEnumerable&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **isExpando**

True if the underlying object is Expando object

```csharp
public bool isExpando { get; private set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **dynamicObject(Object)**

Constructor with the underlying dynamic object
 The dynamic object can by ExpandoObject or any other type of Dynamic Object

```csharp
public dynamicObject(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

## Methods

### **isField(String)**

Check if a field exists

```csharp
public bool isField(string fieldName)
```

#### Parameters

`fieldName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The field name

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
boolean, true if the field exists

### **getValue(String)**

Get the value of the underlying data

```csharp
public object getValue(string fieldName)
```

#### Parameters

`fieldName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Field or property name

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
Object, the value of the field

### **setValue(String, Object)**

Set a value to the underlying data

```csharp
public void setValue(string fieldName, object value)
```

#### Parameters

`fieldName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The field or property name

`value` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The value to set

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>

### **getFieldNames()**

Get all field names names

```csharp
public IEnumerable<string> getFieldNames()
```

#### Returns

[IEnumerable&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
String array with the names

### **isQuotable(String)**

Check if a field is quotable

```csharp
public bool isQuotable(string fieldName)
```

#### Parameters

`fieldName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The field name

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Boolean, true if it is quotable

### **copyTo(IvariablesContainer, Boolean)**

Copy underlying field values to a variables class by merging with the existing values.

```csharp
public void copyTo(IvariablesContainer variables, bool doMerge)
```

#### Parameters

`variables` [IvariablesContainer](./fast.core.ivariablescontainer)<br>
The variables object to receive the field values

`doMerge` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Clone()**

Unsupported method

```csharp
public object Clone()
```

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **createObjectTypeUsingEmit(Dictionary&lt;String, Tuple&lt;Type, Object&gt;&gt;, String)**

Create a dynamically a data type using Reflection.Emit

```csharp
public static Type createObjectTypeUsingEmit(Dictionary<string, Tuple<Type, object>> fieldsAndValues, string nameingPrefix)
```

#### Parameters

`fieldsAndValues` [Dictionary&lt;String, Tuple&lt;Type, Object&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>
A dictionary with field names as key, A Tuple of the Type and Field Value as value.

`nameingPrefix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A name prefix to the inner assembly name, module name and objectType name. Default is 'my' (myAssembly, myModule, myObject)

#### Returns

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
Type

### **createObjectUsingEmit(Boolean, Dictionary&lt;String, Tuple&lt;Type, Object&gt;&gt;, String)**

Create a dynamically an instance of a dynamic object using Reflection.Emit

```csharp
public static object createObjectUsingEmit(bool setValues, Dictionary<string, Tuple<Type, object>> fieldsAndValues, string nameingPrefix)
```

#### Parameters

`setValues` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if the values will be set to the instance of the class

`fieldsAndValues` [Dictionary&lt;String, Tuple&lt;Type, Object&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>
A dictionary with field names as key, A Tuple of the Type and Field Value as value.

`nameingPrefix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A name prefix to the inner assembly name, module name and objectType name. Default is 'my' (myAssembly, myModule, myObject)

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
Type

### **castStringToType(String, Object, Object)**

Cast a type in a string value

```csharp
public static object castStringToType(string type, object value, object defaultValue)
```

#### Parameters

`type` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string containing the requested type. Only ordinary, simple types are supported

`value` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
the value to be casted

`defaultValue` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
Optional, the value to used if the fields value is null.

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
Object, the casted value

#### Exceptions

[NotImplementedException](https://docs.microsoft.com/en-us/dotnet/api/system.notimplementedexception)<br>
Unsupported data type

### **toExpandoObject(Dictionary&lt;String, Object&gt;)**

Convert a Dictionary of string,object (field name, value) to ExpandoObject

```csharp
public static ExpandoObject toExpandoObject(Dictionary<string, object> dictionary)
```

#### Parameters

`dictionary` [Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>
The input dictionary

#### Returns

ExpandoObject<br>
ExpandoObject

### **toDynamicObject(Dictionary&lt;String, Object&gt;)**

Convert a Dictionary of string,object (field name, value) to dynamicObject

```csharp
public static dynamicObject toDynamicObject(Dictionary<string, object> dictionary)
```

#### Parameters

`dictionary` [Dictionary&lt;String, Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>
The input dictionary

#### Returns

[dynamicObject](./fast.types.dynamicobject)<br>
The dynamicObject

---

[`< Back`](./)
