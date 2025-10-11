[`< Back`](./)

---

# datesHelper

Namespace: FAST.Types

```csharp
public static class datesHelper
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [datesHelper](./fast.types.dateshelper)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [ExtensionAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.extensionattribute)

## Methods

### **startOfWeek(DateTime, DayOfWeek)**

get the datetime of the start of the week

```csharp
public static DateTime startOfWeek(DateTime dt, DayOfWeek startOfWeek)
```

#### Parameters

`dt` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

`startOfWeek` [DayOfWeek](https://docs.microsoft.com/en-us/dotnet/api/system.dayofweek)<br>

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

**Remarks:**

http://stackoverflow.com/a/38064/428061

### **startOfMonth(DateTime)**

get the datetime of the start of the month

```csharp
public static DateTime startOfMonth(DateTime dt)
```

#### Parameters

`dt` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

**Remarks:**

http://stackoverflow.com/a/5002582/428061

### **startOfYear(DateTime)**

get datetime of the start of the year

```csharp
public static DateTime startOfYear(DateTime dt)
```

#### Parameters

`dt` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **startOfYear(Int32)**

get datetime of the start of the year

```csharp
public static DateTime startOfYear(int year)
```

#### Parameters

`year` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **endOfYear(DateTime)**

get datetime of the end of the year

```csharp
public static DateTime endOfYear(DateTime dt)
```

#### Parameters

`dt` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **endOfYear(Int32)**

get datetime of the end of the year

```csharp
public static DateTime endOfYear(int year)
```

#### Parameters

`year` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **endOfMonth(DateTime)**

get datetime of the end of month

```csharp
public static DateTime endOfMonth(DateTime dt)
```

#### Parameters

`dt` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **oneDay()**

One day timespan

```csharp
public static TimeSpan oneDay()
```

#### Returns

[TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>

### **getOrthodoxEaster(Int32)**

Get Orthodox easter for requested year

```csharp
public static DateTime getOrthodoxEaster(int year)
```

#### Parameters

`year` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Year of easter

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
DateTime of Orthodox Easter

### **getCatholicEaster(Int32)**

Get Catholic easter for requested year

```csharp
public static DateTime getCatholicEaster(int year)
```

#### Parameters

`year` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Year of easter

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
DateTime of Catholic Easter

### **addBusinessDays(DateTime, Int32, IEnumerable&lt;DateTime&gt;)**

Adds the given number of business days to the [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime).

```csharp
public static DateTime addBusinessDays(DateTime current, int days, IEnumerable<DateTime> holidays)
```

#### Parameters

`current` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The date to be changed.

`days` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Number of business days to be added.

`holidays` [IEnumerable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
An optional list of holiday (non-business) days to consider.

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
A [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime) increased by a given number of business days.

### **subtractBusinessDays(DateTime, Int32, IEnumerable&lt;DateTime&gt;)**

Subtracts the given number of business days to the [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime).

```csharp
public static DateTime subtractBusinessDays(DateTime current, int days, IEnumerable<DateTime> holidays)
```

#### Parameters

`current` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The date to be changed.

`days` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Number of business days to be subtracted.

`holidays` [IEnumerable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
An optional list of holiday (non-business) days to consider.

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
A [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime) increased by a given number of business days.

### **getBusinessDays(DateTime, DateTime, IEnumerable&lt;DateTime&gt;)**

Retrieves the number of business days from two dates

```csharp
public static int getBusinessDays(DateTime startDate, DateTime endDate, IEnumerable<DateTime> holidays)
```

#### Parameters

`startDate` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The inclusive start date

`endDate` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The inclusive end date

`holidays` [IEnumerable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
An optional list of holiday (non-business) days to consider.

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **unixTimeStampToDateTime(Double)**

Converts the UNIX time stamp value to C# DateTime object.

```csharp
public static DateTime unixTimeStampToDateTime(double unixTimeStamp)
```

#### Parameters

`unixTimeStamp` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>
The UNIX time stamp.

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **unixTimeStampToDateTime(String)**

Converts the UNIX time stamp value to C# DateTime object.

```csharp
public static DateTime unixTimeStampToDateTime(string unixTimeStamp)
```

#### Parameters

`unixTimeStamp` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The UNIX time stamp.

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
Invalid UNIX time step.

### **DateTimeToUnixTimeStamp(DateTime)**

Converts the C# DateTime object to UNIX time stamp.

```csharp
public static string DateTimeToUnixTimeStamp(DateTime dateTime)
```

#### Parameters

`dateTime` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The DateTime object.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getEnglishDifferenceBetweenDates(DateTime, DateTime)**

Gets the difference between two dates.

```csharp
public static string getEnglishDifferenceBetweenDates(DateTime date1, DateTime date2)
```

#### Parameters

`date1` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The date1.

`date2` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The date2.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getEnglishFormatedDateTimeString(DateTime)**

Gets the formated date time string.

```csharp
public static string getEnglishFormatedDateTimeString(DateTime dateTime)
```

#### Parameters

`dateTime` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The DateTime object.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getEnglishFormatedDateTimeString(String)**

Gets the formated date time string.

```csharp
public static string getEnglishFormatedDateTimeString(string unixTimestamp)
```

#### Parameters

`unixTimestamp` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Unix time stamp.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
Null or empty string not allowed for time stamp.

### **ConvertDateTimeInTimeZone(DateTime, TimeZoneInfo)**

Converts the UTC date time in time zone date time.

```csharp
public static DateTime ConvertDateTimeInTimeZone(DateTime utcDateTime, TimeZoneInfo timeZoneInfo)
```

#### Parameters

`utcDateTime` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The UTC date time.

`timeZoneInfo` [TimeZoneInfo](https://docs.microsoft.com/en-us/dotnet/api/system.timezoneinfo)<br>
The time zone information.

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **ConvertDateTimeInTimeZone(DateTime, String)**

Converts the UTC date time in time zone date time.
 TimeZoneId can be get from ReadOnlyCollection - TimeZoneInfo.GetSystemTimeZones()

```csharp
public static DateTime ConvertDateTimeInTimeZone(DateTime utcDateTime, string timeZoneId)
```

#### Parameters

`utcDateTime` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The UTC date time.

`timeZoneId` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The time zone identifier string.

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **eachDay(DateTime, DateTime)**

Gets the dates between date range.

```csharp
public static IEnumerable<DateTime> eachDay(DateTime startDate, DateTime endDate)
```

#### Parameters

`startDate` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The startDate.

`endDate` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The endDate.

#### Returns

[IEnumerable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **isBetween(DateTime, DateTime, DateTime, Boolean)**

test if a date is between a date range.

```csharp
public static bool isBetween(DateTime dt, DateTime startDate, DateTime endDate, bool compareTime)
```

#### Parameters

`dt` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The under test date

`startDate` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The startDate.

`endDate` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The endDate.

`compareTime` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **toInteger(TimeSpan)**

```csharp
public static int toInteger(TimeSpan time)
```

#### Parameters

`time` [TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **toShort(TimeSpan)**

```csharp
public static short toShort(TimeSpan time)
```

#### Parameters

`time` [TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>

#### Returns

[Int16](https://docs.microsoft.com/en-us/dotnet/api/system.int16)<br>

### **toHHMM(TimeSpan)**

```csharp
public static string toHHMM(TimeSpan time)
```

#### Parameters

`time` [TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **toHHMMSS(TimeSpan)**

```csharp
public static string toHHMMSS(TimeSpan time)
```

#### Parameters

`time` [TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **ascensionDay(DateTime)**

Calculate Ascencion day

```csharp
public static DateTime ascensionDay(DateTime selectDate)
```

#### Parameters

`selectDate` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
Current date (but not before 1583)

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
DateTime

**Remarks:**

Ascencion day is always 10 days before Whit Sunday.

### **ashWednesday(DateTime)**

Calculate Ash Wednesday

```csharp
public static DateTime ashWednesday(DateTime selectDate)
```

#### Parameters

`selectDate` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
Current date (but not before 1583)

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
DateTime

**Remarks:**

Ash Wednesday marks the start of Lent. This is the 40 day period between before Easter

### **christmasDay(DateTime)**

Get the first day of christmas

```csharp
public static DateTime christmasDay(DateTime selectDate)
```

#### Parameters

`selectDate` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
Date

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
DateTime

**Remarks:**

Is always on December 25.

### **firstSundayOfAdvent(DateTime)**

Calculate the first Sunday of Advent

```csharp
public static DateTime firstSundayOfAdvent(DateTime selectDate)
```

#### Parameters

`selectDate` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
Current date (but not before 1583)

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
DateTime

**Remarks:**

The first sunday of advent is the first sunday at least 4 weeks before christmas

### **getRandomDateTime(Nullable&lt;DateTime&gt;, Nullable&lt;DateTime&gt;)**

Generate random DateTime between range

```csharp
public static DateTime getRandomDateTime(Nullable<DateTime> min, Nullable<DateTime> max)
```

#### Parameters

`min` [Nullable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
The minimum.

`max` [Nullable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
The maximum.

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
DateTime.

### **goodFriday(DateTime)**

Calculate Good Friday

```csharp
public static DateTime goodFriday(DateTime selectDate)
```

#### Parameters

`selectDate` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
Current date (but not before 1583)

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
DateTime

**Remarks:**

Good Friday is the Friday before easter.

### **easterSunday(DateTime)**

Calculate Easter Sunday day

```csharp
public static DateTime easterSunday(DateTime selectDate)
```

#### Parameters

`selectDate` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
Current date (but not before 1583)

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
DateTime.

### **palmSunday(DateTime)**

Calculate Palm Sunday

```csharp
public static DateTime palmSunday(DateTime selectDate)
```

#### Parameters

`selectDate` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
Current date (but not before 1583)

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
DateTime

**Remarks:**

Palm Sunday is the sunday one week before easter.

### **whitSunday(DateTime)**

Calculate Whit Sunday

```csharp
public static DateTime whitSunday(DateTime selectDate)
```

#### Parameters

`selectDate` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
Current date (but not before 1583)

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
DateTime

**Remarks:**

Whit Sunday is always 7 weeks after Easter

### **dateDiff(DateTime, DateTime, DateInterval)**

Dates the difference.

```csharp
public static double dateDiff(DateTime dtStart, DateTime dtEnd, DateInterval interval)
```

#### Parameters

`dtStart` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The dt start.

`dtEnd` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The dt end.

`interval` DateInterval<br>
The interval.

#### Returns

[Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>
System.Int32.

### **toUTCFormatString(DateTime)**

Convert input datetime to UTC format string

```csharp
public static string toUTCFormatString(DateTime dt)
```

#### Parameters

`dt` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
Input Date time

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string, utc format

### **toUTCFormatString()**

Convert the current date and time to UTC format string

```csharp
public static string toUTCFormatString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string, utc format

### **toNullableDateTime(String, IFormatProvider)**

Convert a string to a nullable datetime using the try parse

```csharp
public static Nullable<DateTime> toNullableDateTime(string sValue, IFormatProvider provider)
```

#### Parameters

`sValue` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The input string with date time format

`provider` [IFormatProvider](https://docs.microsoft.com/en-us/dotnet/api/system.iformatprovider)<br>
Optional a format provider

#### Returns

[Nullable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
The nullable datetime

### **nullIfMinimum(DateTime)**

Return null if the input is minimum

```csharp
public static Nullable<DateTime> nullIfMinimum(DateTime dtValue)
```

#### Parameters

`dtValue` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The input value

#### Returns

[Nullable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
Datetime

### **nullIfMinimum(Nullable&lt;DateTime&gt;)**

Return null if the input is minimum

```csharp
public static Nullable<DateTime> nullIfMinimum(Nullable<DateTime> dtValue)
```

#### Parameters

`dtValue` [Nullable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
The input value

#### Returns

[Nullable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
Datetime

---

[`< Back`](./)
