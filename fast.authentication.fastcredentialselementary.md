[`< Back`](./)

---

# fastCredentialsElementary

Namespace: FAST.Authentication

FAST Credentials, elementary fields

```csharp
public class fastCredentialsElementary
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [fastCredentialsElementary](./fast.authentication.fastcredentialselementary)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **passPhrase**

Optional, Pass phrase. Default is empty space.
 This is a client/application specific value.

```csharp
public string passPhrase { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **userName**

User name. Callers user identification unique id/name

```csharp
public string userName { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **userPassword**

Optional, password for the user name

```csharp
public string userPassword { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **tenantID**

Unique identification of the tenant/company etc.

```csharp
public string tenantID { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **fastCredentialsElementary()**

Constructor with no arguments

```csharp
public fastCredentialsElementary()
```

### **fastCredentialsElementary(String, String, String)**

Constructor with the elementary fields as arguments

```csharp
public fastCredentialsElementary(string passPhrase, string userName, string userPassword)
```

#### Parameters

`passPhrase` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Application specific pass phrase

`userName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The user name

`userPassword` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Optional, the password for the username

### **fastCredentialsElementary(String, String)**

Constructor with a token as argument

```csharp
public fastCredentialsElementary(string passPhrase, string token)
```

#### Parameters

`passPhrase` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Application specific pass phrase

`token` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A valid token

---

[`< Back`](./)
