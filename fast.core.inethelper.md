[`< Back`](./)

---

# inetHelper

Namespace: FAST.Core

Helper for internet,TCP,UTP methods, there are different versions for .NET and .NETCORE

```csharp
public static class inetHelper
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [inetHelper](./fast.core.inethelper)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **urlExists(String)**

Check if a URL exists

```csharp
public static bool urlExists(string url)
```

#### Parameters

`url` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Url to check

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Boolean

### **isValidURL(String, Boolean)**

Check if a string contains a URL/URI and optionaly if it is valid

```csharp
public static bool isValidURL(string url, bool isValidOnlyWhenExists)
```

#### Parameters

`url` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string with the URI/URL

`isValidOnlyWhenExists` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if has to check the existance of it

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
boolean, true if it is valid

### **httpToStringAsync(Uri, HttpClient)**

Http to string

```csharp
public static Task<string> httpToStringAsync(Uri uri, HttpClient client)
```

#### Parameters

`uri` Uri<br>
The requested URI

`client` HttpClient<br>
Optional, the http client to use

#### Returns

[Task&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1)<br>
String with the http content or null

### **httpToString(Uri, HttpClient)**

Http to string
 Synchronous version (use with caution in UI or performance-critical code)

```csharp
public static string httpToString(Uri uri, HttpClient client)
```

#### Parameters

`uri` Uri<br>
The requested URI

`client` HttpClient<br>
Optional, the http client to use

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String with the http content or null

### **findAllIPs()**

Find all IPs of the local machine

```csharp
public static List<IPAddress> findAllIPs()
```

#### Returns

[List&lt;IPAddress&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

### **urlCombine(String, String)**

Combines the url base and the relative url into one, consolidating the '/' between them

```csharp
public static string urlCombine(string baseUrl, string relativeUrl)
```

#### Parameters

`baseUrl` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`relativeUrl` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The relative path to combine

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The merged url

### **urlCombine(String, String[])**

Combines the url base and the array of relatives urls into one, consolidating the '/' between them

```csharp
public static string urlCombine(string baseUrl, String[] relativePaths)
```

#### Parameters

`baseUrl` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`relativePaths` [String[]](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The merged url

### **getBaseUrl(String)**

```csharp
public static string getBaseUrl(string endpoints)
```

#### Parameters

`endpoints` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **removeEndingApiVersion(String, String)**

Remove the ending (if exists) api version from a url

```csharp
public static string removeEndingApiVersion(string url, string apiVersion)
```

#### Parameters

`url` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The input url

`apiVersion` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
optional the API version to remove. If not specified the default is '/api-v' from the end of the url.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The url without the api version

### **getWebServiceEndpoint(String)**

Return the endpoint of a URL

```csharp
public static string getWebServiceEndpoint(string url)
```

#### Parameters

`url` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string, the endpoint

### **removeLastPartOfUrl(String, Boolean)**

Remove the last part of an input Url

The URL: https://example.com/api/v1 will return: https://example.com/api

```csharp
public static string removeLastPartOfUrl(string url, bool expectAValidUri)
```

#### Parameters

`url` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The input Url

`expectAValidUri` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if the input is a well formated Uri. The return will reconstructed. False if is a part of Url (like endpoint)

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
stirng, the remaining Url

### **removeFirstPartOfUrl(String, Boolean)**

Remove the first part of an input Url

The URL: https://example.com/api/v1 will return: https://example.com/api

```csharp
public static string removeFirstPartOfUrl(string url, bool expectAValidUri)
```

#### Parameters

`url` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The input Url

`expectAValidUri` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if the input is a well formated Uri. The return will reconstructed. False if is a part of Url (like endpoint)

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
stirng, the remaining Url

### **queryStringToDictionary(String)**

Convert url query string to IDictionary value key pair

```csharp
public static IDictionary<string, string> queryStringToDictionary(string queryString)
```

#### Parameters

`queryString` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
query string value

#### Returns

[IDictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2)<br>
IDictionary value key pair

### **extractDomainNameFromURL(String)**

Extract a domain name from a full URL

```csharp
public static string extractDomainNameFromURL(string Url)
```

#### Parameters

`Url` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Full URL

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Domain

### **ip4ToNumber(String)**

Gets a number from a IPv4

```csharp
public static decimal ip4ToNumber(string Ip)
```

#### Parameters

`Ip` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
IPv4 to convert in a number

#### Returns

[Decimal](https://docs.microsoft.com/en-us/dotnet/api/system.decimal)<br>
System.Decimal.

### **checkIPValid(String)**

Checks the ip valid.

```csharp
public static string checkIPValid(string strIP)
```

#### Parameters

`strIP` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string ip.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
System.String.

### **udpBroadcast(Int32, String)**

UDP Broadcast a string value to a Port

```csharp
public static void udpBroadcast(int port, string message)
```

#### Parameters

`port` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The message to broad cast

### **udpListen(Int32, Func&lt;String, Boolean&gt;, Nullable&lt;TimeSpan&gt;)**



```csharp
public static void udpListen(int port, Func<string, bool> incomingMessage, Nullable<TimeSpan> listenForDuration)
```

#### Parameters

`port` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Port to listen

`incomingMessage` [Func&lt;String, Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-2)<br>
The lamda method to handle the incoming message. If returns true, the listening loop will stop

`listenForDuration` [Nullable&lt;TimeSpan&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
The duration to listen, or, null value for ever loop

### **downloadFileAndSave(HttpClient, String, String, Boolean)**

Download a file and save it at a specific location

```csharp
public static Task<bool> downloadFileAndSave(HttpClient httpClient, string downloadUrl, string destinationFilePath, bool hideTheExceptions)
```

#### Parameters

`httpClient` HttpClient<br>
The input HttpClient

`downloadUrl` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The full path to download

`destinationFilePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The full file path to save the downloaded file

`hideTheExceptions` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if hide the exceptions

#### Returns

[Task&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1)<br>
Boolean,True, if succeed, False if an error when the exceptions are hidden

### **downloadFileToMemoryStreamAsync(HttpClient, String, Boolean)**

Download a file and return it as MemoryStream

```csharp
public static Task<MemoryStream> downloadFileToMemoryStreamAsync(HttpClient httpClient, string downloadUrl, bool hideTheExceptions)
```

#### Parameters

`httpClient` HttpClient<br>
The input HttpClient

`downloadUrl` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The full path to download

`hideTheExceptions` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if hide the exceptions

#### Returns

[Task&lt;MemoryStream&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1)<br>
MemoryStream,if succeed, null if an error when the exceptions are hidden

### **downloadFileToMemoryStream(HttpClient, String, Boolean)**

Download a file and return it as MemoryStream

```csharp
public static MemoryStream downloadFileToMemoryStream(HttpClient httpClient, string downloadUrl, bool hideTheExceptions)
```

#### Parameters

`httpClient` HttpClient<br>
The input HttpClient

`downloadUrl` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The full path to download

`hideTheExceptions` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if hide the exceptions

#### Returns

[MemoryStream](https://docs.microsoft.com/en-us/dotnet/api/system.io.memorystream)<br>
MemoryStream,if succeed, null if an error when the exceptions are hidden

---

[`< Back`](./)
