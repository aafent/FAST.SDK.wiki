[`< Back`](./)

---

# markdown

Namespace: FAST.Tools

Markdown is a text-to-HTML conversion tool for web writers. 
 Markdown allows you to write using an easy-to-read, easy-to-write plain text format, 
 then convert it to structurally valid XHTML (or HTML).
 for more see: https://commonmark.org/

```csharp
public class markdown
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [markdown](./fast.tools.markdown)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **emptyElementSuffix**

use "&gt;" for HTML output, or " /&gt;" for XHTML output

```csharp
public string emptyElementSuffix { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **linkEmails**

when false, email addresses will never be auto-linked 
 WARNING: this is a significant deviation from the markdown spec

```csharp
public bool linkEmails { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **strictBoldItalic**

when true, bold and italic require non-word characters on either side 
 WARNING: this is a significant deviation from the markdown spec

```csharp
public bool strictBoldItalic { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **asteriskIntraWordEmphasis**

when true, asterisks may be used for intraword emphasis
 this does nothing if StrictBoldItalic is false

```csharp
public bool asteriskIntraWordEmphasis { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **autoNewLines**

when true, RETURN becomes a literal newline 
 WARNING: this is a significant deviation from the markdown spec

```csharp
public bool autoNewLines { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **autoHyperlink**

when true, (most) bare plain URLs are auto-hyperlinked 
 WARNING: this is a significant deviation from the markdown spec

```csharp
public bool autoHyperlink { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **version**

current version of MarkdownSharp; 
 see http://code.google.com/p/markdownsharp/ for the latest code or to contribute

```csharp
public string version { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **markdown()**

Create a new Markdown instance using default options

```csharp
public markdown()
```

### **markdown(Boolean)**

Create a new Markdown instance and optionally load options from a configuration
 file. There they should be stored in the appSettings section, available options are:
 Markdown.StrictBoldItalic (true/false)
 Markdown.EmptyElementSuffix ("&gt;" or " /&gt;" without the quotes)
 Markdown.LinkEmails (true/false)
 Markdown.AutoNewLines (true/false)
 Markdown.AutoHyperlink (true/false)
 Markdown.AsteriskIntraWordEmphasis (true/false)

```csharp
public markdown(bool loadOptionsFromConfigFile)
```

#### Parameters

`loadOptionsFromConfigFile` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **markdown(markdownOptions)**

Create a new Markdown instance and set the options from the MarkdownOptions object.

```csharp
public markdown(markdownOptions options)
```

#### Parameters

`options` [markdownOptions](./fast.tools.markdownoptions)<br>

## Methods

### **transform(String)**

Transforms the provided Markdown-formatted text to HTML; 
 see http://en.wikipedia.org/wiki/Markdown

```csharp
public string transform(string text)
```

#### Parameters

`text` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

**Remarks:**

The order in which other subs are called here is
 essential. Link and image substitutions need to happen before
 EscapeSpecialChars(), so that any *'s or _'s in the a
 and img tags get encoded.

---

[`< Back`](./)
