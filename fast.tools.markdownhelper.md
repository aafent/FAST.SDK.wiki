[`< Back`](./)

---

# markdownHelper

Namespace: FAST.Tools

Markdown helping methods

```csharp
public static class markdownHelper
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [markdownHelper](./fast.tools.markdownhelper)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **asMarkdownTable(StringBuilder, DataTable)**

Convert datatable into markdown table

```csharp
public static void asMarkdownTable(StringBuilder builder, DataTable source)
```

#### Parameters

`builder` [StringBuilder](https://docs.microsoft.com/en-us/dotnet/api/system.text.stringbuilder)<br>
The string builder instance

`source` DataTable<br>
The datatable

### **toTwoDimArray(List&lt;String&gt;)**

Convert a markdown table to two dimensions array

```csharp
public static String[,] toTwoDimArray(List<string> input)
```

#### Parameters

`input` [List&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

#### Returns

[String[,]](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **toMarkdownTable&lt;T&gt;(IEnumerable&lt;T&gt;)**

Convert a collection to markdown table

```csharp
public static string toMarkdownTable<T>(IEnumerable<T> source)
```

#### Type Parameters

`T`<br>
The type of the collection items

#### Parameters

`source` IEnumerable&lt;T&gt;<br>
The collection

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **extractTables(String)**

Extract tables from an markdown input

```csharp
public static List<string> extractTables(string input)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The markdown

#### Returns

[List&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>
A list of strings. Each item is a markdown table

### **stripMarkdownTags(String)**

Strip markdown tags from a content 
 based on: https://github.com/stiang/remove-markdown/blob/master/index.js

```csharp
public static string stripMarkdownTags(string content)
```

#### Parameters

`content` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The markdown

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String, the content without the markdown tags

---

[`< Back`](./)
