[`< Back`](./)

---

# stringCipher

Namespace: FAST.Strings

```csharp
public static class stringCipher
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [stringCipher](./fast.strings.stringcipher)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **encrypt(String, String)**

Encrypt a string using the supplied key. Encoding is done using RSA encryption.

```csharp
public static string encrypt(string plainText, string passPhrase)
```

#### Parameters

`plainText` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String that must be encrypted.

`passPhrase` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Encryption key

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A string representing a byte array separated by a minus sign.

### **decrypt(String, String)**

Decrypt a string using the supplied key. Decoding is done using RSA encryption.

```csharp
public static string decrypt(string cipherText, string passPhrase)
```

#### Parameters

`cipherText` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String that must be decrypted.

`passPhrase` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Decryption key.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The decrypted string or null if decryption failed.

### **onewayEncrypt(String)**

```csharp
public static string onewayEncrypt(string clearText)
```

#### Parameters

`clearText` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **onewayEncryptIsSame(String, String)**

```csharp
public static bool onewayEncryptIsSame(string clearText, string onewayEncrypted)
```

#### Parameters

`clearText` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`onewayEncrypted` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **createMD5(String)**

```csharp
public static string createMD5(string input)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
