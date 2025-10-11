[`< Back`](./)

---

# IDataRecord_nullSafeGetterExtentions

Namespace: FAST.Data

Extentions of IDataRecord.

```csharp
public static class IDataRecord_nullSafeGetterExtentions
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [IDataRecord_nullSafeGetterExtentions](./fast.data.idatarecord_nullsafegetterextentions)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [ExtensionAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.extensionattribute)

## Methods

### **getValueOrDefault&lt;T&gt;(IDataRecord, String)**

Get Value or a Defult

```csharp
public static T getValueOrDefault<T>(IDataRecord row, string fieldName)
```

#### Type Parameters

`T`<br>

#### Parameters

`row` IDataRecord<br>
The IDataRecord

`fieldName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The field name

#### Returns

T<br>

### **getValueOrDefault&lt;T&gt;(IDataRecord, Int32)**

Get Value or a Defult

```csharp
public static T getValueOrDefault<T>(IDataRecord row, int ordinal)
```

#### Type Parameters

`T`<br>

#### Parameters

`row` IDataRecord<br>
The IDataRecord

`ordinal` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The ordinal number of the field

#### Returns

T<br>

---

[`< Back`](./)
