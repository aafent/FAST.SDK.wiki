[`< Back`](./)

---

# reflectionHelper

Namespace: FAST.Core

Reflection Helper

```csharp
public class reflectionHelper
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [reflectionHelper](./fast.core.reflectionhelper)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **simpleTypes**

A collection with the simple types

```csharp
public static List<Type> simpleTypes { get; }
```

#### Property Value

[List&lt;Type&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

## Constructors

### **reflectionHelper()**

```csharp
public reflectionHelper()
```

## Methods

### **getPublicProperties(Type)**

Get all public properties of a type

```csharp
public static PropertyInfo[] getPublicProperties(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The type

#### Returns

[PropertyInfo[]](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.propertyinfo)<br>
Array of properties

### **getProperties(Type, propertiesChangeability, BindingFlags)**

Get properties of a type

```csharp
public static PropertyInfo[] getProperties(Type type, propertiesChangeability changeability, BindingFlags bindingFlags)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`changeability` [propertiesChangeability](./fast.core.reflectionhelper.propertieschangeability)<br>

`bindingFlags` [BindingFlags](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.bindingflags)<br>

#### Returns

[PropertyInfo[]](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.propertyinfo)<br>

#### Exceptions

[NotImplementedException](https://docs.microsoft.com/en-us/dotnet/api/system.notimplementedexception)<br>

### **getFieldsAndProperties(Type, propertiesChangeability, BindingFlags)**

Get fields and properties of a type

```csharp
public static MemberInfo[] getFieldsAndProperties(Type type, propertiesChangeability changeability, BindingFlags bindingFlags)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`changeability` [propertiesChangeability](./fast.core.reflectionhelper.propertieschangeability)<br>

`bindingFlags` [BindingFlags](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.bindingflags)<br>

#### Returns

[MemberInfo[]](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.memberinfo)<br>

### **getFieldsAndProperites(Type, propertiesChangeability, BindingFlags)**

#### Caution

Change getFieldsAndProperites() with getFieldsAndProperties()

---

```csharp
public static MemberInfo[] getFieldsAndProperites(Type type, propertiesChangeability changeability, BindingFlags bindingFlags)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`changeability` [propertiesChangeability](./fast.core.reflectionhelper.propertieschangeability)<br>

`bindingFlags` [BindingFlags](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.bindingflags)<br>

#### Returns

[MemberInfo[]](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.memberinfo)<br>

### **getMemberName&lt;T&gt;(Expression&lt;Func&lt;T&gt;&gt;)**

```csharp
public static string getMemberName<T>(Expression<Func<T>> memberExpression)
```

#### Type Parameters

`T`<br>

#### Parameters

`memberExpression` Expression&lt;Func&lt;T&gt;&gt;<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getMemberValue(MemberInfo, Object)**

Get value from an instance of a given member

```csharp
public static object getMemberValue(MemberInfo memberInfo, object forObject)
```

#### Parameters

`memberInfo` [MemberInfo](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.memberinfo)<br>
the member (property or field)

`forObject` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
the instance to the object to get the value

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
the value

#### Exceptions

[NotImplementedException](https://docs.microsoft.com/en-us/dotnet/api/system.notimplementedexception)<br>

### **getValue(MemberInfo, Object)**

#### Caution

Replace the method getValue() with the getMemberValue()

---

```csharp
public static object getValue(MemberInfo memberInfo, object forObject)
```

#### Parameters

`memberInfo` [MemberInfo](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.memberinfo)<br>

`forObject` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **setMemberValue(Object, String, Object)**

Sets the value of a property or field (by name) on the given object instance.
 Returns the old value.

```csharp
public static object setMemberValue(object instance, string name, object value)
```

#### Parameters

`instance` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The object instance to modify.

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The name of the property or field.

`value` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The new value to set.

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The old value of the property or field.

### **trySetPropertyValue&lt;TObject&gt;(TObject, String, Object, IFormatProvider)**

Sets the value of a property on an object using its string name.
 Handles basic type conversions for common types (strings, numbers, bools, enums).

```csharp
public static bool trySetPropertyValue<TObject>(TObject obj, string propertyName, object value, IFormatProvider culture)
```

#### Type Parameters

`TObject`<br>
The type of the object whose property is being set.

#### Parameters

`obj` TObject<br>
The instance of the object to modify.

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The name of the property to set.

`value` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The new value to assign to the property.

`culture` [IFormatProvider](https://docs.microsoft.com/en-us/dotnet/api/system.iformatprovider)<br>
Optional: The culture to use for type conversions. Defaults to InvariantCulture.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if the property was successfully set, false otherwise.

### **copyValues&lt;T, U&gt;(T, U)**

Copy all values of members with same name

```csharp
public static void copyValues<T, U>(T source, U dest)
```

#### Type Parameters

`T`<br>
Type of Source

`U`<br>
Type of Destination

#### Parameters

`source` T<br>
Source

`dest` U<br>
Destination

### **copyNonEmptyValues&lt;T, U&gt;(T, U)**

Copy all values of members with same name, if the source is non empty

```csharp
public static void copyNonEmptyValues<T, U>(T source, U dest)
```

#### Type Parameters

`T`<br>
Type of Source

`U`<br>
Type of Destination

#### Parameters

`source` T<br>
Source

`dest` U<br>
Destination

### **copyAndReturnValues&lt;T, U&gt;(T, U)**

Copy all values of members with same name, and return the destination
 is used to create dot notated expressions.

```csharp
public static U copyAndReturnValues<T, U>(T source, U dest)
```

#### Type Parameters

`T`<br>
Type of Source

`U`<br>
Type of Destination

#### Parameters

`source` T<br>
Source

`dest` U<br>
Destination

#### Returns

U<br>
the destination

### **replaceEmptyStrings&lt;T&gt;(List&lt;T&gt;, String, Boolean)**

Replace empty strings with a given value

```csharp
public static void replaceEmptyStrings<T>(List<T> list, string replacement, bool applyTrim)
```

#### Type Parameters

`T`<br>

#### Parameters

`list` List&lt;T&gt;<br>

`replacement` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`applyTrim` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **replaceEmptyStrings&lt;T&gt;(T, String, Boolean)**

Replace empty strings with a given value

```csharp
public static void replaceEmptyStrings<T>(T instanceToReplace, string replacement, bool applyTrim)
```

#### Type Parameters

`T`<br>

#### Parameters

`instanceToReplace` T<br>

`replacement` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`applyTrim` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **replaceString&lt;T&gt;(T, String, String)**

Replace a string with another string in all string properties and fields

```csharp
public static void replaceString<T>(T instanceToReplace, string search, string replacement)
```

#### Type Parameters

`T`<br>

#### Parameters

`instanceToReplace` T<br>

`search` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`replacement` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **replaceString&lt;T&gt;(List&lt;T&gt;, String, String)**

Replace a string with another string in all string properties and fields

```csharp
public static void replaceString<T>(List<T> list, string search, string replacement)
```

#### Type Parameters

`T`<br>

#### Parameters

`list` List&lt;T&gt;<br>

`search` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`replacement` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **isSimpleType(Type)**

Check if a type is a simple type

```csharp
public static bool isSimpleType(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isCollection(PropertyInfo)**

Check if a property is a collection

```csharp
public static bool isCollection(PropertyInfo property)
```

#### Parameters

`property` [PropertyInfo](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.propertyinfo)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isCollection(FieldInfo)**

Check if a field is a collection

```csharp
public static bool isCollection(FieldInfo field)
```

#### Parameters

`field` [FieldInfo](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.fieldinfo)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isCollection(Type)**

Check if a type is a collection

```csharp
public static bool isCollection(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isNullable(Type)**

Check if a type is nullable

```csharp
public static bool isNullable(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **containsAnyOfTheInterfaces(Type, String[])**

Check if the input type contains any of the given interfaces

```csharp
public static bool containsAnyOfTheInterfaces(Type typeToCheck, String[] interfaces)
```

#### Parameters

`typeToCheck` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
Type to check

`interfaces` [String[]](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Collection with interfaces to check

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true or false

### **isInheritedFrom(Type, Type)**

Check if a input type has a specific ancestor

```csharp
public static bool isInheritedFrom(Type typeToExamine, Type lookupForAncestor)
```

#### Parameters

`typeToExamine` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`lookupForAncestor` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true or false

### **containsAnyBaseType(Type, Func&lt;Type, Boolean&gt;)**

Check if the given class contains any of the base type
 Usefull when we have a type in hand and wish to know if something is true of any of its base types.

```csharp
public static bool containsAnyBaseType(Type type, Func<Type, bool> predicate)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The type to examine

`predicate` [Func&lt;Type, Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-2)<br>
Predicate to filter the types

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true or false

### **containsAnyBaseType(Type)**

Check if the given class contains any of the base type
 Usefull when we have a type in hand and wish to know if something is true of any of its base types.

```csharp
public static bool containsAnyBaseType(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
the type to examine

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true or false

### **isParticularGeneric(Type, Type)**

Check if a particular type is a particular generic

```csharp
public static bool isParticularGeneric(Type type, Type generic)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
type to check

`generic` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
the generic type

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **fieldsAndProperiteWithAttribute&lt;TAttribute&gt;(Object)**

```csharp
public static MemberInfo[] fieldsAndProperiteWithAttribute<TAttribute>(object model)
```

#### Type Parameters

`TAttribute`<br>

#### Parameters

`model` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[MemberInfo[]](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.memberinfo)<br>

### **attributeInstance&lt;TAttribute&gt;(MemberInfo)**

Returns an instance to the attribute of a member (field or property)

```csharp
public static TAttribute attributeInstance<TAttribute>(MemberInfo field)
```

#### Type Parameters

`TAttribute`<br>
The attribute

#### Parameters

`field` [MemberInfo](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.memberinfo)<br>
the requested member

#### Returns

TAttribute<br>
The instance of the attribute

### **getAttributeValue&lt;TAttribute, TValue&gt;(Type, Func&lt;TAttribute, TValue&gt;)**

Get a value from an attribute of a type

```csharp
public static TValue getAttributeValue<TAttribute, TValue>(Type type, Func<TAttribute, TValue> valueSelector)
```

#### Type Parameters

`TAttribute`<br>

`TValue`<br>

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`valueSelector` Func&lt;TAttribute, TValue&gt;<br>

#### Returns

TValue<br>

### **underlyingType(MemberInfo)**

Get the underlying type of a member

```csharp
public static Type underlyingType(MemberInfo member)
```

#### Parameters

`member` [MemberInfo](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.memberinfo)<br>

#### Returns

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>

### **getTypeName(Type)**

Get the name of a type, if it is nullable then return the underlying type name

```csharp
public static string getTypeName(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getBaseTypes(Type)**

Get base types

```csharp
public static IEnumerable<Type> getBaseTypes(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The type to examine

#### Returns

[IEnumerable&lt;Type&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
A collection with the base types

### **getInstance(String)**

Get an instance of an object full qualified name

```csharp
public static object getInstance(string fullyQualifiedName)
```

#### Parameters

`fullyQualifiedName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
returns an instance of the type object

### **getInstance&lt;T&gt;(String)**

Get an instance of an object full qualified name

```csharp
public static T getInstance<T>(string fullyQualifiedName)
```

#### Type Parameters

`T`<br>
The object`s type

#### Parameters

`fullyQualifiedName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

T<br>
returns an instance of the type T

### **getInstance&lt;T&gt;()**

Get an instance of an object full qualified name

```csharp
public static T getInstance<T>()
```

#### Type Parameters

`T`<br>
The object`s type

#### Returns

T<br>

### **isNumericType(Type)**

Check if a type is numeric type

```csharp
public static bool isNumericType(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
the type to check

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if it is numeric type

### **isNumericType(Object)**

Check if an object represents a numeric type

```csharp
public static bool isNumericType(object o)
```

#### Parameters

`o` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if it is numeric type

### **toDataTable(Type)**

Create a datatable from a class

```csharp
public static DataTable toDataTable(Type dataClass)
```

#### Parameters

`dataClass` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

#### Returns

DataTable<br>

### **getLinkerTime(Assembly, TimeZoneInfo)**

Get the time of build(link) of the source code
 Example: var linkTimeLocal = GetLinkerTime(Assembly.GetExecutingAssembly());

```csharp
public static DateTime getLinkerTime(Assembly assembly, TimeZoneInfo target)
```

#### Parameters

`assembly` [Assembly](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.assembly)<br>

`target` [TimeZoneInfo](https://docs.microsoft.com/en-us/dotnet/api/system.timezoneinfo)<br>

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **getFunc&lt;FType&gt;(Object, MethodInfo)**

```csharp
public static Func<FType> getFunc<FType>(object obj, MethodInfo methodInfo)
```

#### Type Parameters

`FType`<br>

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

`methodInfo` [MethodInfo](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo)<br>

#### Returns

Func&lt;FType&gt;<br>

---

[`< Back`](./)
