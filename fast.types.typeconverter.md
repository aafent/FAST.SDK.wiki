[`< Back`](./)

---

# typeConverter

Namespace: FAST.Types

A helper collection for type casting and convertions

```csharp
public static class typeConverter
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [typeConverter](./fast.types.typeconverter)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **convertObjectUsingLambda&lt;TResult&gt;(Object)**

Convert input object to specific TResult type by using compiling on the fly
 lamdba expression. The technic can convert (cast) classes with 
 implicit or explicit operators from the assignment.

```csharp
public static TResult convertObjectUsingLambda<TResult>(object obj)
```

#### Type Parameters

`TResult`<br>

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

TResult<br>

### **convertObject&lt;TResult&gt;(Object)**

Converts anything to anything (when is possible) by combining all the casting and convertion technics

```csharp
public static TResult convertObject<TResult>(object obj)
```

#### Type Parameters

`TResult`<br>

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

TResult<br>

---

[`< Back`](./)
