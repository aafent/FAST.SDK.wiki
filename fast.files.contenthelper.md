[`< Back`](./)

---

# contentHelper

Namespace: FAST.Files

```csharp
public static class contentHelper
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [contentHelper](./fast.files.contenthelper)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **convertTo(contentModel, contentModelTypes)**

```csharp
public static contentModel convertTo(contentModel input, contentModelTypes typeToConvert)
```

#### Parameters

`input` [contentModel](./fast.services.models.contentmodel)<br>

`typeToConvert` [contentModelTypes](./fast.services.models.contentmodeltypes)<br>

#### Returns

[contentModel](./fast.services.models.contentmodel)<br>

### **createFromPlainInput(String, contentModelTypes)**

```csharp
public static contentModel createFromPlainInput(string input, contentModelTypes toType)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`toType` [contentModelTypes](./fast.services.models.contentmodeltypes)<br>

#### Returns

[contentModel](./fast.services.models.contentmodel)<br>

### **createFromPlainInput(Byte[], contentModelTypes, Encoding)**

```csharp
public static contentModel createFromPlainInput(Byte[] input, contentModelTypes toType, Encoding encoding)
```

#### Parameters

`input` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

`toType` [contentModelTypes](./fast.services.models.contentmodeltypes)<br>

`encoding` [Encoding](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding)<br>

#### Returns

[contentModel](./fast.services.models.contentmodel)<br>

### **createFromAnyInput(String, contentModelTypes)**

```csharp
public static contentModel createFromAnyInput(string input, contentModelTypes inputType)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`inputType` [contentModelTypes](./fast.services.models.contentmodeltypes)<br>

#### Returns

[contentModel](./fast.services.models.contentmodel)<br>

### **toString(contentModel)**

```csharp
public static string toString(contentModel input)
```

#### Parameters

`input` [contentModel](./fast.services.models.contentmodel)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
