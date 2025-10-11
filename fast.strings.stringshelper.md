[`< Back`](./)

---

# stringsHelper

Namespace: FAST.Strings

helper with string functions

```csharp
public class stringsHelper
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [stringsHelper](./fast.strings.stringshelper)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **latinAlphabet**

#### Caution

use: stringValue.latinCapitalAlphabet26Letters

---

```csharp
public static string latinAlphabet { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **numericDigits**

#### Caution

use: stringValue.numericOnlyDigits

---

```csharp
public static string numericDigits { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **whiteSpace**

#### Caution

use: stringValue.whiteSpace

---

```csharp
public static string whiteSpace { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **doubleWhiteSpace**

#### Caution

use: stringValue.doubleWhiteSpace

---

```csharp
public static string doubleWhiteSpace { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **stringsHelper()**

```csharp
public stringsHelper()
```

## Methods

### **reverse(String)**

Reverse string

```csharp
public static string reverse(string input)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string to reverse

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
System.string

### **mapNull(Object)**

Gets empty String if passed value of type object is of type Null/Nothing

```csharp
public static string mapNull(object input)
```

#### Parameters

`input` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
val

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
System.String

**Remarks:**



### **mapNull(String)**

Gets empty String if passed string value is of type Null/Nothing

```csharp
public static string mapNull(string input)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
val

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
System.String

**Remarks:**



### **mapNullOrEmpty(String, String)**

Checks if a string is null or empty and returns String if not Empty else returns the emptyValue

```csharp
public static string mapNullOrEmpty(string input, string emptyValue)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
the input string

`emptyValue` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
value to return if input is empty or null

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string

### **zip(String)**

```csharp
public static string zip(string value)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **zip(Byte[])**

```csharp
public static string zip(Byte[] byteArray)
```

#### Parameters

`byteArray` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **unZip(String)**

```csharp
public static string unZip(string value)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **unZip(Byte[])**

```csharp
public static string unZip(Byte[] bytes)
```

#### Parameters

`bytes` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **doubleQuote(String)**

```csharp
public static string doubleQuote(string value)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **toBooleanString(String, Boolean)**

```csharp
public static string toBooleanString(string value, bool defaultValue)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`defaultValue` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **charMap(String, String, String)**

```csharp
public static string charMap(string charSetFrom, string charSetTo, string stringToMap)
```

#### Parameters

`charSetFrom` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`charSetTo` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`stringToMap` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **toGreeklish(String)**

```csharp
public static string toGreeklish(string greek)
```

#### Parameters

`greek` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **toGreekUpperWithoutAccesnts(String)**

```csharp
public static string toGreekUpperWithoutAccesnts(string greek)
```

#### Parameters

`greek` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **toGreekCommonPhonetic(String, Boolean)**

```csharp
public static string toGreekCommonPhonetic(string greek, bool returnAsGreeklish)
```

#### Parameters

`greek` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`returnAsGreeklish` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **toInt(String, Int32)**

```csharp
public static int toInt(string value, int valueForNullOrEmpty)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`valueForNullOrEmpty` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **addTo(String, String, String, Object[])**

```csharp
public static string addTo(string input, string delimiter, string whatToAdd, Object[] formatArgs)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`delimiter` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`whatToAdd` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`formatArgs` [Object[]](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **addLine(String, String, Object[])**

```csharp
public static string addLine(string input, string whatToAdd, Object[] formatArgs)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`whatToAdd` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`formatArgs` [Object[]](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **indexOfNth(String, String, Int32)**

```csharp
public static int indexOfNth(string input, string value, int nth)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`nth` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **startWithAnyOf(String, IEnumerable&lt;String&gt;)**

Check if a string start's with any string item of a collection

```csharp
public bool startWithAnyOf(string input, IEnumerable<string> list)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string to check

`list` [IEnumerable&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
The collection of string items

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True, if any collection item if the start of the input string

### **replaceMultiple(String, String[], String)**

Replace multiple old values with a new value

```csharp
public string replaceMultiple(string input, String[] oldValues, string newValue)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string to perform the replaces

`oldValues` [String[]](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A collection of the old values

`newValue` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The new value

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string, the replaced string

### **beautifyXML(String)**

```csharp
public static string beautifyXML(string xml)
```

#### Parameters

`xml` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **loremText()**

```csharp
public static string loremText()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **repeatString(String, Int32)**

this is to emulate what's evailable in PHP

```csharp
public static string repeatString(string text, int count)
```

#### Parameters

`text` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`count` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **isDateTime(String, String)**

Checks if date with dateFormat is parse-able to System.DateTime format returns boolean value if true else false

```csharp
public static bool isDateTime(string value, string dateFormat)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String date

`dateFormat` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
date format example dd/MM/yyyy HH:mm:ss

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
boolean True False if is valid System.DateTime

### **splitTo&lt;T&gt;(String, Char[])**

Returns an enumerable collection of the specified type containing the substrings in this instance that are
 delimited by elements of a specified Char array

```csharp
public static IEnumerable<T> splitTo<T>(string value, Char[] separator)
```

#### Type Parameters

`T`<br>
The type of the element to return in the collection, this type must implement IConvertible.

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`separator` [Char[]](https://docs.microsoft.com/en-us/dotnet/api/system.char)<br>
An array of Unicode characters that delimit the substrings in this instance, an empty array containing no
 delimiters, or null.

#### Returns

IEnumerable&lt;T&gt;<br>
An enumerable collection whose elements contain the substrings in this instance that are delimited by one or more
 characters in separator.

### **splitTo&lt;T&gt;(String, StringSplitOptions, Char[])**

Returns an enumerable collection of the specified type containing the substrings in this instance that are
 delimited by elements of a specified Char array

```csharp
public static IEnumerable<T> splitTo<T>(string value, StringSplitOptions options, Char[] separator)
```

#### Type Parameters

`T`<br>
The type of the element to return in the collection, this type must implement IConvertible.

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`options` [StringSplitOptions](https://docs.microsoft.com/en-us/dotnet/api/system.stringsplitoptions)<br>
StringSplitOptions [StringSplitOptions](https://docs.microsoft.com/en-us/dotnet/api/system.stringsplitoptions)

`separator` [Char[]](https://docs.microsoft.com/en-us/dotnet/api/system.char)<br>
An array of Unicode characters that delimit the substrings in this instance, an empty array containing no
 delimiters, or null.

#### Returns

IEnumerable&lt;T&gt;<br>
An enumerable collection whose elements contain the substrings in this instance that are delimited by one or more
 characters in separator.

### **toEnum&lt;T&gt;(String, T)**

Converts string to its Enum type
 Checks of string is a member of type T enum before converting
 if fails returns default enum

```csharp
public static T toEnum<T>(string value, T defaultValue)
```

#### Type Parameters

`T`<br>
generic type

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string representation of the enumeration name or underlying value to convert

`defaultValue` T<br>

#### Returns

T<br>
Enum object

**Remarks:**

enumType is not an System.Enum.-or- value is either an empty string ("") or
                    only contains white space.-or- value is a name, but not one of the named constants defined for the enumeration

### **isInteger(String)**

Function checks if a string is a valid int32 value

```csharp
public static bool isInteger(string value)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
val

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Boolean True if is Integer else False

### **capitalize(String)**

Read in a sequence of words from standard input and capitalize each
 one (make first letter uppercase; make rest lowercase).

```csharp
public static string capitalize(string input)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Word with capitalization

### **firstCharacter(String)**

Gets first character in string

```csharp
public static string firstCharacter(string value)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
val

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
System.string

### **lastCharacter(String)**

Gets last character in string

```csharp
public static string lastCharacter(string value)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
val

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
System.string

### **endsWithIgnoreCase(String, String)**

Check a String ends with another string ignoring the case.

```csharp
public static bool endsWithIgnoreCase(string value, string suffix)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string

`suffix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
suffix

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true or false

### **startsWithIgnoreCase(String, String)**

Check a String starts with another string ignoring the case.

```csharp
public static bool startsWithIgnoreCase(string value, string prefix)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string

`prefix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
prefix

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true or false

### **left(String, Int32)**

Extracts the left part of the input string limited with the length parameter

```csharp
public static string left(string value, int length)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The input string to take the left part from

`length` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The total number characters to take from the input string

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The substring starting at startIndex 0 until length

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
input is null

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception)<br>
Length is smaller than zero or higher than the length of input

### **right(String, Int32)**

Extracts the right part of the input string limited with the length parameter

```csharp
public static string right(string value, int length)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The input string to take the right part from

`length` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The total number characters to take from the input string

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The substring taken from the input string

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
input is null

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception)<br>
Length is smaller than zero or higher than the length of input

### **truncate(String, Int32, String)**

Truncate String and append (optional) a value at the end (eg "...")

```csharp
public static string truncate(string input, int maxLength, string valueToAppendIfTruncate)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String to be truncated

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
number of chars to truncate

`valueToAppendIfTruncate` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
if truncate append this value (eg "...")

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string

**Remarks:**



### **doesNotStartWith(String, String)**

Check if a string does not start with prefix

```csharp
public static bool doesNotStartWith(string value, string prefix)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string to evaluate

`prefix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
prefix

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true if string does not match prefix else false, null values will always evaluate to false

### **doesNotEndWith(String, String)**

Check if a string does not end with prefix

```csharp
public static bool doesNotEndWith(string value, string suffix)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string to evaluate

`suffix` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
suffix

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true if string does not match prefix else false, null values will always evaluate to false

### **getLast(String, Int32)**

Gets the last.

```csharp
public static string getLast(string source, int tailLength)
```

#### Parameters

`source` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The source.

`tailLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Length of the tail.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
System.String.

### **stripHTML(String)**

Remove all HTML tags from a string

```csharp
public static string stripHTML(string input)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The input.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
System.String.

### **substringBetween(String, String, String, StringComparison)**

Takes a substring between two anchor strings (or the end of the string if that anchor is null)

```csharp
public static string substringBetween(string this, string from, string until, StringComparison comparison)
```

#### Parameters

`this` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
a string

`from` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
an optional string to search after

`until` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
an optional string to search before

`comparison` [StringComparison](https://docs.microsoft.com/en-us/dotnet/api/system.stringcomparison)<br>
an optional comparison for the search

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
a substring based on the search

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
from: Failed to find an instance of the first anchor

### **truncateString(String, Int32)**

Truncate a string after maxLength characters.

```csharp
public static string truncateString(string str, int maxLength)
```

#### Parameters

`str` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string.

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The maximum length.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A string truncates after maxLength characters. If the string length is less the maxLength, return the string

### **truncateString(String, Int32, Boolean)**

Truncate a string after maxLength characters.

```csharp
public static string truncateString(string str, int maxLength, bool addFullStop)
```

#### Parameters

`str` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string.

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The maximum length.

`addFullStop` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if set to `true` [add full stop].

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A string truncates after maxLength characters. If the string length is less the maxLength, return the string

### **randomString(String, Int32)**

Returns a random string with random alphanumeric characters

```csharp
public static string randomString(string str, int length)
```

#### Parameters

`str` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string.

`length` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
String length

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A string with random alphanumeric characters

### **isPalindrome(String)**

Check if a string is Palindrome (left to right same as right to left)

```csharp
public bool isPalindrome(string input)
```

#### Parameters

`input` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
input string to check

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Boolean, true if it is palidrome string

### **splitIntoChunks(String, Int32)**

Split a string into chunks

```csharp
public static IEnumerable<string> splitIntoChunks(string str, int chunkSize)
```

#### Parameters

`str` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The input (big) string

`chunkSize` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The size of each chunk

#### Returns

[IEnumerable&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

#### Exceptions

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception)<br>

### **foreachChunk(String, Int32, Action&lt;String&gt;)**

Foreach Chunk of chunkSize to the anonyomus function codeToDo

```csharp
public static void foreachChunk(string str, int chunkSize, Action<string> codeToDo)
```

#### Parameters

`str` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The input (big) string

`chunkSize` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The size of each chunk

`codeToDo` [Action&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.action-1)<br>
The anonynous function with one string argument as input where is the chunk

---

[`< Back`](./)
