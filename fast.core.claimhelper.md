[`< Back`](./)

---

# claimHelper

Namespace: FAST.Core

Claim Helper Class

```csharp
public static class claimHelper
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [claimHelper](./fast.core.claimhelper)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **getClaim(IEnumerable&lt;Claim&gt;, String)**

Gets a claim from a list of claims

```csharp
public static Claim getClaim(IEnumerable<Claim> claims, string claimName)
```

#### Parameters

`claims` [IEnumerable&lt;Claim&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
The claims.

`claimName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Name of the claim.

#### Returns

Claim<br>
Claim.

### **getClaimValue(IEnumerable&lt;Claim&gt;, String)**

Gets the value of the requested claim if it exists

```csharp
public static string getClaimValue(IEnumerable<Claim> claims, string claimName)
```

#### Parameters

`claims` [IEnumerable&lt;Claim&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
The claims.

`claimName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Name of the claim.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
System.String.

### **hasRole(IEnumerable&lt;Claim&gt;, String)**

Determines whether the specified role name has role.

```csharp
public static bool hasRole(IEnumerable<Claim> claims, string roleName)
```

#### Parameters

`claims` [IEnumerable&lt;Claim&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
The claims.

`roleName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Name of the role.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the specified role name has role; otherwise, `false`.

### **hasRoles(IEnumerable&lt;Claim&gt;, String)**

Determines whether the specified role name has roles.

```csharp
public static bool hasRoles(IEnumerable<Claim> claims, string roleName)
```

#### Parameters

`claims` [IEnumerable&lt;Claim&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
The claims.

`roleName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Name of the role.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the specified role name has roles; otherwise, `false`.

### **updateClaim(List&lt;Claim&gt;, String, String)**

Updates a claim with a new value

```csharp
public static void updateClaim(List<Claim> claims, string claimName, string newValue)
```

#### Parameters

`claims` [List&lt;Claim&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>
The claims.

`claimName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Name of the claim.

`newValue` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The new value.

---

[`< Back`](./)
