[`< Back`](./)

---

# aesCryptography

Namespace: FAST.Files

```csharp
public class aesCryptography
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [aesCryptography](./fast.files.aescryptography)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Constructors

### **aesCryptography()**

```csharp
public aesCryptography()
```

## Methods

### **encrypt(Byte[], Byte[], Byte[])**

```csharp
public Byte[] encrypt(Byte[] data, Byte[] key, Byte[] iv)
```

#### Parameters

`data` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

`key` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

`iv` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

#### Returns

[Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

### **encrypt(Byte[])**

```csharp
public Byte[] encrypt(Byte[] data)
```

#### Parameters

`data` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

#### Returns

[Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

### **decrypt(Byte[], Byte[], Byte[])**

```csharp
public Byte[] decrypt(Byte[] data, Byte[] key, Byte[] iv)
```

#### Parameters

`data` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

`key` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

`iv` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

#### Returns

[Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

### **decrypt(Byte[])**

```csharp
public Byte[] decrypt(Byte[] data)
```

#### Parameters

`data` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

#### Returns

[Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

---

[`< Back`](./)
