[`< Back`](./)

---

# IcopyTo&lt;T&gt;

Namespace: FAST.Core

Interface for classes that are Cloneable and supporting copy method

```csharp
public interface IcopyTo<T> : System.ICloneable
```

#### Type Parameters

`T`<br>
The type of the destination object

Implements [ICloneable](https://docs.microsoft.com/en-us/dotnet/api/system.icloneable)

## Methods

### **copyTo(T, Boolean)**

Copy this contents or properties to a destination object

```csharp
void copyTo(T dest, bool doMerge)
```

#### Parameters

`dest` T<br>
The destination object

`doMerge` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Optional, Merge with the destination values. Default is: true

---

[`< Back`](./)
