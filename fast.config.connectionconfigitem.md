[`< Back`](./)

---

# connectionConfigItem

Namespace: FAST.Config

Connection configuration Item

```csharp
public class connectionConfigItem
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [connectionConfigItem](./fast.config.connectionconfigitem)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **environment**

The working environment

```csharp
public string environment { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **name**

The name of the connection item

```csharp
public string name { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **role**

The Role of the connection

```csharp
public string role { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **provider**

An ADO provider. Default is the ODBC

```csharp
public adoProviderTypes provider { get; set; }
```

#### Property Value

[adoProviderTypes](./fast.db.adoprovidertypes)<br>

### **providerOverride**

A provider's override

```csharp
public string providerOverride { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **cs**

The connection string or the URL

```csharp
public string cs { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **comments**

Comments of the connection

```csharp
public string comments { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **tag**

Tags, comma seperated list.

```csharp
public string tag { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **connectionConfigItem()**

```csharp
public connectionConfigItem()
```

## Methods

### **getProvider(connectionConfigItem, Boolean)**

Return the provider of a connectionConfigItem

```csharp
public static string getProvider(connectionConfigItem item, bool toUpper)
```

#### Parameters

`item` [connectionConfigItem](./fast.config.connectionconfigitem)<br>
The item to extract the provider

`toUpper` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Optional, if true (default) the provider will returnd in uppercase

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String, the provider

---

[`< Back`](./)
