[`< Back`](./)

---

# markdownOptions

Namespace: FAST.Tools

Options for configuring MarkdownSharp.
 see: https://commonmark.org/

```csharp
public class markdownOptions
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [markdownOptions](./fast.tools.markdownoptions)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **autoHyperlink**

when true, (most) bare plain URLs are auto-hyperlinked 
 WARNING: this is a significant deviation from the markdown spec

```csharp
public bool autoHyperlink { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **autoNewlines**

when true, RETURN becomes a literal newline 
 WARNING: this is a significant deviation from the markdown spec

```csharp
public bool autoNewlines { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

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

## Constructors

### **markdownOptions()**

```csharp
public markdownOptions()
```

---

[`< Back`](./)
