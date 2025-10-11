[`< Back`](./)

---

# sessionToken

Namespace: FAST.Authentication

FAST Session Token, handling class.

```csharp
public class sessionToken : IsessionToken
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [sessionToken](./fast.authentication.sessiontoken)<br>
Implements [IsessionToken](./fast.authentication.isessiontoken)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **passPhrase**

The Application Specific Pass-Phrase

```csharp
public string passPhrase { set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **passPhase**

#### Caution

Rename the property to: passPhrase

---

```csharp
public string passPhase { set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **isValid**

True if the Token is valid

```csharp
public bool isValid { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **token**

The Underlining Token

```csharp
public string token { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **userName**

The user name of the Token

```csharp
public string userName { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **userPassword**

The optional user password for the token

```csharp
public string userPassword { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **tenantID**

The Tenant ID

```csharp
public string tenantID { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **realUserName**

The real user name, in case of impersonation

```csharp
public string realUserName { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **impersonating**

True if the Token is impersonating enabled

```csharp
public bool impersonating { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **credentials**

Get elementary credentials class

```csharp
public fastCredentialsElementary credentials { get; }
```

#### Property Value

[fastCredentialsElementary](./fast.authentication.fastcredentialselementary)<br>

### **data**

The Application specific data are encoded to the session token

```csharp
public object data { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

## Constructors

### **sessionToken()**

Constructor without arguments

```csharp
public sessionToken()
```

### **sessionToken(String)**

Constructor with the Token as argument

```csharp
public sessionToken(string token)
```

#### Parameters

`token` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **sessionToken(String, String)**

Constructor with the pass-phrase and the token as argument

```csharp
public sessionToken(string passPhrase, string token)
```

#### Parameters

`passPhrase` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`token` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **setUser(String, String)**

Set the user name and password in the token

```csharp
public void setUser(string name, string password)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The user name

`password` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Optional, the password

### **impersonate(String)**

Impersonate the current user

```csharp
public void impersonate(string impersonateUserName)
```

#### Parameters

`impersonateUserName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The new user name

### **deImpersonate()**

Stop the impersonation

```csharp
public void deImpersonate()
```

### **isValidToken(String, String)**

Check if a token is valid

```csharp
public static bool isValidToken(string token, string passPhrase)
```

#### Parameters

`token` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The token

`passPhrase` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Optional, the pass phrase

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **invalidTokenErrorTo(IserviceResponse)**

Return an invalid Token error

```csharp
public static void invalidTokenErrorTo(IserviceResponse instanceToSet)
```

#### Parameters

`instanceToSet` [IserviceResponse](./fast.core.models.iserviceresponse)<br>

### **invalidTokenErrorTo(IserviceResponse, String)**

Return an invalid Token error

```csharp
public static void invalidTokenErrorTo(IserviceResponse instanceToSet, string errortext)
```

#### Parameters

`instanceToSet` [IserviceResponse](./fast.core.models.iserviceresponse)<br>

`errortext` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **invalidTokenErrorTo(IerrorCarrier)**

Return an invalid Token error

```csharp
public static void invalidTokenErrorTo(IerrorCarrier instanceToSet)
```

#### Parameters

`instanceToSet` [IerrorCarrier](./fast.core.models.ierrorcarrier)<br>

### **tryGetValidSession(String, sessionToken&, String)**



```csharp
public static bool tryGetValidSession(string token, sessionToken& session, string passPhrase)
```

#### Parameters

`token` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The token

`session` [sessionToken&](./fast.authentication.sessiontoken&)<br>
Out, The session

`passPhrase` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Optional, set pass-phrase

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
bool, true if is a valid token

### **unauthorized&lt;T&gt;(T)**

Return an unauthorized error

```csharp
public static T unauthorized<T>(T result)
```

#### Type Parameters

`T`<br>

#### Parameters

`result` T<br>

#### Returns

T<br>

---

[`< Back`](./)
