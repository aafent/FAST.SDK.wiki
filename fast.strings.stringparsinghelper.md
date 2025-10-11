[`< Back`](./)

---

# stringParsingHelper

Namespace: FAST.Strings

string methods oriented to parsing process

```csharp
public static class stringParsingHelper
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [stringParsingHelper](./fast.strings.stringparsinghelper)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Fields

### **noWordFound**

```csharp
public static int noWordFound;
```

### **unclosedQuoteFound**

```csharp
public static int unclosedQuoteFound;
```

## Methods

### **nextWord(String, String, Int32, Boolean, String&)**

```csharp
public static int nextWord(string input, string extraValidCharacters, int startingPosition, bool bypassFirstWhite, String& wordFound)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extraValidCharacters` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`startingPosition` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`bypassFirstWhite` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`wordFound` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **nextWord(String, String, Int32, Boolean, stringsPair, String&, Boolean&)**

```csharp
public static int nextWord(string input, string extraValidCharacters, int startingPosition, bool bypassFirstWhite, stringsPair quotes, String& wordFound, Boolean& foundInQuotes)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extraValidCharacters` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`startingPosition` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`bypassFirstWhite` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`quotes` [stringsPair](./fast.strings.stringspair)<br>

`wordFound` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`foundInQuotes` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/system.boolean&)<br>

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **keepLetters(String, String)**

```csharp
public static string keepLetters(string input, string extraValidCharacters)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extraValidCharacters` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **keepNumbers(String, String)**

```csharp
public static string keepNumbers(string input, string extraValidCharacters)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`extraValidCharacters` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **subStrings(String, String, String)**

```csharp
public static IEnumerable<string> subStrings(string input, string startToken, string endToken)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`startToken` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`endToken` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IEnumerable&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **subStringsFirstOrNull(String, String, String)**

```csharp
public static string subStringsFirstOrNull(string input, string startToken, string endToken)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`startToken` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`endToken` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **subStringsFirstOrEmpty(String, String, String)**

```csharp
public static string subStringsFirstOrEmpty(string input, string startToken, string endToken)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`startToken` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`endToken` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **trySplitBetweenTokens(String, String, String, String&, String&, String&, String&)**

```csharp
public static bool trySplitBetweenTokens(string input, string beginToken, string endToken, String& beforeString, String& betweenWithoutSurroundingTokens, String& betweenString, String& afterString)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`beginToken` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`endToken` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`beforeString` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`betweenWithoutSurroundingTokens` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`betweenString` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`afterString` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **trySplitBetweenTokens(String, String, String, String&, String&, String&)**

```csharp
public static bool trySplitBetweenTokens(string input, string beginToken, string endToken, String& beforeString, String& betweenString, String& afterString)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`beginToken` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`endToken` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`beforeString` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`betweenString` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`afterString` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **tryInsertBetweenTokens(String, String, String, String, String&)**

```csharp
public static bool tryInsertBetweenTokens(string input, string beginToken, string endToken, string textToInsert, String& newText)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`beginToken` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`endToken` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`textToInsert` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`newText` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isEmpty(String)**

```csharp
public static bool isEmpty(string value)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isNotEmpty(String)**

```csharp
public static bool isNotEmpty(string value)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **tryOffsetValue(String, Boolean&, Int16&, Single&)**

```csharp
public static bool tryOffsetValue(string input, Boolean& isAbsolute, Int16& multiplier, Single& value)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`isAbsolute` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/system.boolean&)<br>

`multiplier` [Int16&](https://docs.microsoft.com/en-us/dotnet/api/system.int16&)<br>

`value` [Single&](https://docs.microsoft.com/en-us/dotnet/api/system.single&)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **quotedSplit(String, String, String)**

```csharp
public static IEnumerable<string> quotedSplit(string s, string delim, string quoteCharacter)
```

#### Parameters

`s` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`delim` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`quoteCharacter` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IEnumerable&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **removeWhiteSpace(String)**

```csharp
public static string removeWhiteSpace(string text)
```

#### Parameters

`text` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **removeMoreThanOneWhiteSpace(String)**

keep only one white space between words. 
 Method uses regexpressions and maybe is slow

```csharp
public static string removeMoreThanOneWhiteSpace(string text)
```

#### Parameters

`text` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
the multi-spaced text

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
the single spaced text

### **removeQuotesIfAny(String)**

Remove quotes, if found, around the string.

```csharp
public static string removeQuotesIfAny(string text)
```

#### Parameters

`text` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Text with quotes or without quotes

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Text without quotes

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
If `text` is

### **splitStringWithCharNotInsideQuotes(String, Char)**

Split a string into a list of strings using a specified character.<br>
 Everything inside quotes are ignored.

```csharp
public static List<string> splitStringWithCharNotInsideQuotes(string input, char toSplitAt)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A string to split

`toSplitAt` [Char](https://docs.microsoft.com/en-us/dotnet/api/system.char)<br>
The character to use to split with

#### Returns

[List&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>
A List of strings that was delimited by the `toSplitAt` character

### **removeChars(String, Char[])**

Remove Characters from string

```csharp
public static string removeChars(string input, Char[] chars)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string to remove characters

`chars` [Char[]](https://docs.microsoft.com/en-us/dotnet/api/system.char)<br>
array of chars

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
System.string

### **replace(String, Char[])**

Replace specified characters with an empty string.

```csharp
public static string replace(string input, Char[] chars)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
the string

`chars` [Char[]](https://docs.microsoft.com/en-us/dotnet/api/system.char)<br>
list of characters to replace from the string

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
System.string

### **parseStringToAddToCsv(String)**

Appends String quotes for type CSV data

```csharp
public static string parseStringToAddToCsv(string value)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
val

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

**Remarks:**



### **removePrefix(String, String, Boolean)**

Removes the first part of the string, if no match found return original string

```csharp
public static string removePrefix(string value, string prefix, bool ignoreCase)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string to remove prefix

`prefix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
prefix

`ignoreCase` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Indicates whether the compare should ignore case

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
trimmed string with no prefix or original string

### **removeSuffix(String, String, Boolean)**

Removes the end part of the string, if no match found return original string

```csharp
public static string removeSuffix(string value, string suffix, bool ignoreCase)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string to remove suffix

`suffix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
suffix

`ignoreCase` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Indicates whether the compare should ignore case

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
trimmed string with no suffix or original string

### **appendSuffixIfMissing(String, String, Boolean)**

Appends the suffix to the end of the string if the string does not already end in the suffix.

```csharp
public static string appendSuffixIfMissing(string value, string suffix, bool ignoreCase)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string to append suffix

`suffix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
suffix

`ignoreCase` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Indicates whether the compare should ignore case

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **appendPrefixIfMissing(String, String, Boolean)**

Appends the prefix to the start of the string if the string does not already start with prefix.

```csharp
public static string appendPrefixIfMissing(string value, string prefix, bool ignoreCase)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string to append prefix

`prefix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
prefix

`ignoreCase` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Indicates whether the compare should ignore case

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **toTextElements(String)**

ToTextElements

```csharp
public static IEnumerable<string> toTextElements(string value)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IEnumerable&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **containsTag(String, String, String)**

Check if a delimited tag list, contains specific tag
 The default list is the comma seperated list.

```csharp
public static bool containsTag(string allTags, string tagToCheck, string delimiter)
```

#### Parameters

`allTags` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The comma seperated tag list

`tagToCheck` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The tag to check

`delimiter` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Optional,the delimiter. Default is comma

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if exists

### **toLinesArray(String)**

To array of lines. Each item is one line

```csharp
public static String[] toLinesArray(string input)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The input string

#### Returns

[String[]](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String array, one line per item

---

[`< Back`](./)
