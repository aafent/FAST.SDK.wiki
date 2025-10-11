[`< Back`](./)

---

# dataMappingProcessorAbstract

Namespace: FAST.Data

The data mapping abstract processor

```csharp
public abstract class dataMappingProcessorAbstract
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [dataMappingProcessorAbstract](./fast.data.datamappingprocessorabstract)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **parse(dataMappingOptions, dataMappingDirection, String)**

Parse the expression, 
 the passed metadata are stored in the options class

```csharp
public void parse(dataMappingOptions options, dataMappingDirection definitionDirection, string mappingExpression)
```

#### Parameters

`options` [dataMappingOptions](./fast.data.datamappingoptions)<br>
The mapping options

`definitionDirection` [dataMappingDirection](./fast.data.datamappingdirection)<br>
The definition of the directions of the mapping expression

`mappingExpression` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The definition of the mapping expression

### **map&lt;T&gt;(dataMappingDirection, dataMappingOptions, dataMappingDirection, String, T)**

Map input data using the expression

```csharp
public T map<T>(dataMappingDirection currentDirection, dataMappingOptions options, dataMappingDirection definitionDirection, string mappingExpression, T input)
```

#### Type Parameters

`T`<br>
The type of the value to be mapped

#### Parameters

`currentDirection` [dataMappingDirection](./fast.data.datamappingdirection)<br>
The current directions, can be incoming or outgoing

`options` [dataMappingOptions](./fast.data.datamappingoptions)<br>
The mapping options

`definitionDirection` [dataMappingDirection](./fast.data.datamappingdirection)<br>
The definition of the directions of the mapping expression

`mappingExpression` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The definition of the mapping expression

`input` T<br>
The input value (string)

#### Returns

T<br>
Type,The return value casted to the given type

### **map&lt;T&gt;(dataMappingDirection, dataMappingOptions, T)**

Mapping used parrsed expression

```csharp
public T map<T>(dataMappingDirection currentDirection, dataMappingOptions options, T input)
```

#### Type Parameters

`T`<br>
The type of the value to be mapped

#### Parameters

`currentDirection` [dataMappingDirection](./fast.data.datamappingdirection)<br>
The current directions, can be incoming or outgoing

`options` [dataMappingOptions](./fast.data.datamappingoptions)<br>
The mapping options

`input` T<br>
The input value (string)

#### Returns

T<br>
Type,The return value casted to the given type

### **map&lt;T&gt;(dataMappingDirection, dataMappingOptions, String, T)**

Mapping for specific direction

```csharp
public T map<T>(dataMappingDirection currentDirection, dataMappingOptions options, string mappingExpression, T input)
```

#### Type Parameters

`T`<br>
The type of the value to be mapped

#### Parameters

`currentDirection` [dataMappingDirection](./fast.data.datamappingdirection)<br>
The current directions, can be incoming or outgoing

`options` [dataMappingOptions](./fast.data.datamappingoptions)<br>
The mapping options

`mappingExpression` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The definition of the mapping expression

`input` T<br>
The input value (string)

#### Returns

T<br>
Type,The return value casted to the given type

### **mapIncoming&lt;T&gt;(dataMappingOptions, String, T)**

Map incoming data

```csharp
public T mapIncoming<T>(dataMappingOptions options, string mappingExpression, T input)
```

#### Type Parameters

`T`<br>
The type of the value to be mapped

#### Parameters

`options` [dataMappingOptions](./fast.data.datamappingoptions)<br>
The mapping options

`mappingExpression` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The definition of the mapping expression

`input` T<br>
The input value (string)

#### Returns

T<br>
Type,The return value casted to the given type

### **mapOutgoing&lt;T&gt;(dataMappingOptions, String, T)**

Map outgoing data

```csharp
public T mapOutgoing<T>(dataMappingOptions options, string mappingExpression, T input)
```

#### Type Parameters

`T`<br>
The type of the value to be mapped

#### Parameters

`options` [dataMappingOptions](./fast.data.datamappingoptions)<br>
The mapping options

`mappingExpression` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The definition of the mapping expression

`input` T<br>
The input value (string)

#### Returns

T<br>
Type,The return value casted to the given type

### **mapIncoming&lt;T&gt;(dataMappingOptions, T)**

Map incoming data

```csharp
public T mapIncoming<T>(dataMappingOptions options, T input)
```

#### Type Parameters

`T`<br>
The type of the value to be mapped

#### Parameters

`options` [dataMappingOptions](./fast.data.datamappingoptions)<br>
The mapping options

`input` T<br>
The input value (string)

#### Returns

T<br>
Type,The return value casted to the given type

### **mapOutgoing&lt;T&gt;(dataMappingOptions, T)**

Map outgoing data

```csharp
public T mapOutgoing<T>(dataMappingOptions options, T input)
```

#### Type Parameters

`T`<br>
The type of the value to be mapped

#### Parameters

`options` [dataMappingOptions](./fast.data.datamappingoptions)<br>
The mapping options

`input` T<br>
The input value (string)

#### Returns

T<br>
Type,The return value casted to the given type

### **castValue(Type, String)**

Cast a string value to given type,
 It is wrapped non-static method of the static dataMappingHelper.castValue()

```csharp
public object castValue(Type toType, string value)
```

#### Parameters

`toType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The type to return

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string value to be casted

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The value casted to the requested type

### **tryMapping(Boolean, String, Object, Object&)**

Abstract method to implement a IDENTIFIER mapping

```csharp
public abstract bool tryMapping(bool isIncoming, string identifier, object input, Object& value)
```

#### Parameters

`isIncoming` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True for Incoming directions, False for outgoing

`identifier` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The mapping identifier

`input` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The input value

`value` [Object&](https://docs.microsoft.com/en-us/dotnet/api/system.object&)<br>
The output value

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Boolean, true if the mapping succeeds

### **tryMapping(Boolean, String, String, Object, Object&)**

Abstract method to implement a IDENTIFIER mapping

```csharp
public abstract bool tryMapping(bool isIncoming, string identifier, string args, object input, Object& value)
```

#### Parameters

`isIncoming` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True for Incoming directions, False for outgoing

`identifier` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The mapping identifier

`args` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The arguments to the identifier

`input` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The input value

`value` [Object&](https://docs.microsoft.com/en-us/dotnet/api/system.object&)<br>
The output value

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Boolean, true if the mapping succeeds

---

[`< Back`](./)
