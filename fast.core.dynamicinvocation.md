[`< Back`](./)

---

# dynamicInvocation

Namespace: FAST.Core

Dynamic Invocation Helper Class

```csharp
public abstract class dynamicInvocation
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [dynamicInvocation](./fast.core.dynamicinvocation)

## Methods

### **Invoke&lt;TRet&gt;(Object, Type, String, Object[])**

Invoke a method or property dynamically

```csharp
public static TRet Invoke<TRet>(object Obj, Type ObjType, string MethodName, Object[] CallerParams)
```

#### Type Parameters

`TRet`<br>

#### Parameters

`Obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
Instance with the method

`ObjType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
Type type of the object

`MethodName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A string with the name of the method

`CallerParams` [Object[]](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
Object array as arguments

#### Returns

TRet<br>
Type return value of return type

---

[`< Back`](./)
