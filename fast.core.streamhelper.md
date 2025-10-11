[`< Back`](./)

---

# streamHelper

Namespace: FAST.Core

Utility to help reading bytes and strings of a [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)

```csharp
public static class streamHelper
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [streamHelper](./fast.core.streamhelper)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **readLineAsBytes(Stream)**

Read a line from the stream.
 A line is interpreted as all the bytes read until a CRLF or LF is encountered.<br>
 CRLF pair or LF is not included in the string.

```csharp
public static Byte[] readLineAsBytes(Stream stream)
```

#### Parameters

`stream` [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)<br>
The stream from which the line is to be read

#### Returns

[Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>
A line read from the stream returned as a byte array or  if no bytes were readable from the stream

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
If `stream` is

### **readLineAsAscii(Stream)**

Read a line from the stream. [streamHelper.readLineAsBytes(Stream)](./fast.core.streamhelper#readlineasbytesstream) for more documentation.

```csharp
public static string readLineAsAscii(Stream stream)
```

#### Parameters

`stream` [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)<br>
The stream to read from

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A line read from the stream or  if nothing could be read from the stream

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
If `stream` is

### **streamFromString(String)**

Converts a string to a steam.
 use always with a using statement eg: using(var stream = streamHelper.streamFromString("xxxx") ){}

```csharp
public static Stream streamFromString(string input)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
the string to pass to the stream

#### Returns

[Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)<br>

### **streamToFileAsync(Stream, String)**

Copy a stream to a file Asynchronus

```csharp
public static Task streamToFileAsync(Stream streamWithFileContent, string fileName)
```

#### Parameters

`streamWithFileContent` [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)<br>
Stream with the content of the file

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The full file path

#### Returns

[Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task)<br>
Task (void)

### **downloadToStreamAsync(String)**

Download a url to a stream

```csharp
public static Task<Stream> downloadToStreamAsync(string url)
```

#### Parameters

`url` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Url to download

#### Returns

[Task&lt;Stream&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1)<br>
Memory Stream

### **streamToString(Stream, Encoding)**

Stream to string

```csharp
public static string streamToString(Stream stream, Encoding encoding)
```

#### Parameters

`stream` [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)<br>
The input Stream

`encoding` [Encoding](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding)<br>
The encoding, optional, default is UTF8

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **streamToStream&lt;TSource, TDestination&gt;(TSource, TDestination, Boolean, Boolean)**

Convert memory stream to file stream

```csharp
public static void streamToStream<TSource, TDestination>(TSource sourceStream, TDestination destinationStream, bool hideException, bool positionReset)
```

#### Type Parameters

`TSource`<br>

`TDestination`<br>

#### Parameters

`sourceStream` TSource<br>
Source Input stream

`destinationStream` TDestination<br>
Destination Output Stream

`hideException` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Hide or not the exceptions

`positionReset` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True:reset the position of the input and output position to 0, False:do not, default is true

### **streamToStreamByRef&lt;TSource, TDestination&gt;(TSource, TDestination&, Boolean, Boolean)**

Convert memory stream to file stream. The Destination Stream is by ref

```csharp
public static void streamToStreamByRef<TSource, TDestination>(TSource sourceStream, TDestination& destinationStream, bool hideException, bool positionReset)
```

#### Type Parameters

`TSource`<br>

`TDestination`<br>

#### Parameters

`sourceStream` TSource<br>
Source Input stream

`destinationStream` TDestination&<br>
byref, Destination Output Stream

`hideException` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Hide or not the exceptions

`positionReset` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True:reset the position of the input and output position to 0, False:do not, default is true

---

[`< Back`](./)
