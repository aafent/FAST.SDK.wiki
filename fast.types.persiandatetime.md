[`< Back`](./)

---

# persianDateTime

Namespace: FAST.Types

Represents an instant in time, typically expressed as a date and time of day in the persian calendar.

```csharp
public class persianDateTime
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [persianDateTime](./fast.types.persiandatetime)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Fields

### **AM**

```csharp
public static string AM;
```

### **PM**

```csharp
public static string PM;
```

### **mode**

Specifies the persian date and time mode to determining the PersianDateTime.Now.

```csharp
public static persianDateTimeMode mode;
```

### **daylightSavingTimeStart**

```csharp
public static TimeSpan daylightSavingTimeStart;
```

### **daylightSavingTimeEnd**

```csharp
public static TimeSpan daylightSavingTimeEnd;
```

### **daylightSavingTime**

```csharp
public static TimeSpan daylightSavingTime;
```

### **offsetFromUtc**

```csharp
public static TimeSpan offsetFromUtc;
```

### **persianTimeZoneInfo**

A System.TimeZoneInfo object that represents the persian time zone.

```csharp
public static TimeZoneInfo persianTimeZoneInfo;
```

## Properties

### **now**

Gets a PersianDateTime object that is set to the current date and time in the persian calendar on this computer.

```csharp
public static persianDateTime now { get; }
```

#### Property Value

[persianDateTime](./fast.types.persiandatetime)<br>

### **year**

Gets the year component of the date represented by this instance.

```csharp
public int year { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **month**

Gets the month component of the date represented by this instance.

```csharp
public int month { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **day**

Gets the day of the month represented by this instance.

```csharp
public int day { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **hour**

Gets the hour component of the date represented by this instance.

```csharp
public int hour { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **minute**

Gets the minute component of the date represented by this instance.

```csharp
public int minute { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **second**

Gets the seconds component of the date represented by this instance.

```csharp
public int second { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **millisecond**

Gets the milliseconds component of the date represented by this instance.

```csharp
public int millisecond { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **ticks**

Gets the number of ticks that represent the date and time of this instance.

```csharp
public long ticks { get; }
```

#### Property Value

[Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>

### **timeOfDay**

Gets the time of day for this instance.

```csharp
public TimeSpan timeOfDay { get; }
```

#### Property Value

[TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>

### **timeOfYear**

Gets the time of year for this instance.

```csharp
public TimeSpan timeOfYear { get; }
```

#### Property Value

[TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>

### **timeOfMonth**

Gets the time of month for this instance.

```csharp
public TimeSpan timeOfMonth { get; }
```

#### Property Value

[TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>

### **timeOfWeek**

Gets the time of week for this instance.

```csharp
public TimeSpan timeOfWeek { get; }
```

#### Property Value

[TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>

### **daysInYear**

Returns the number of days in the year represented by this instance.

```csharp
public int daysInYear { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **daysInMonth**

Returns the number of days in the month represented by this instance.

```csharp
public int daysInMonth { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **dayOfYear**

Gets the day of the year represented by this instance.

```csharp
public int dayOfYear { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **dayOfWeek**

Gets the day of the week represented by this instance.

```csharp
public int dayOfWeek { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **dayName**

Gets the name of the day of the week represented by this instance.

```csharp
public string dayName { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **monthName**

Gets the name of the month represented by this instance.

```csharp
public string monthName { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **date**

Gets the date component of this instance.

```csharp
public persianDateTime date { get; }
```

#### Property Value

[persianDateTime](./fast.types.persiandatetime)<br>

### **firstDayOfYear**

Gets the first day of the year represented by this instance.

```csharp
public persianDateTime firstDayOfYear { get; }
```

#### Property Value

[persianDateTime](./fast.types.persiandatetime)<br>

### **lastDayOfYear**

Gets the last day of the year represented by this instance.

```csharp
public persianDateTime lastDayOfYear { get; }
```

#### Property Value

[persianDateTime](./fast.types.persiandatetime)<br>

### **firstDayOfMonth**

Gets the first day of the month represented by this instance.

```csharp
public persianDateTime firstDayOfMonth { get; }
```

#### Property Value

[persianDateTime](./fast.types.persiandatetime)<br>

### **lastDayOfMonth**

Gets the last day of the month represented by this instance.

```csharp
public persianDateTime lastDayOfMonth { get; }
```

#### Property Value

[persianDateTime](./fast.types.persiandatetime)<br>

### **firstDayOfWeek**

Gets the first day of the week represented by this instance.

```csharp
public persianDateTime firstDayOfWeek { get; }
```

#### Property Value

[persianDateTime](./fast.types.persiandatetime)<br>

### **lastDayOfWeek**

Gets the last day of the week represented by this instance.

```csharp
public persianDateTime lastDayOfWeek { get; }
```

#### Property Value

[persianDateTime](./fast.types.persiandatetime)<br>

## Constructors

### **persianDateTime(DateTime)**

Initializes a new instance of the PersianDateTime class to a specified dateTime.

```csharp
public persianDateTime(DateTime dateTime)
```

#### Parameters

`dateTime` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
A date and time in the Gregorian calendar.

### **persianDateTime(Int32)**

Initializes a new instance of the PersianDateTime class to the specified persian date.

```csharp
public persianDateTime(int persianDate)
```

#### Parameters

`persianDate` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The persian date

### **persianDateTime(Int32, Int16)**

Initializes a new instance of the PersianDateTime class to the specified persian date and time.

```csharp
public persianDateTime(int persianDate, short time)
```

#### Parameters

`persianDate` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The persian date.

`time` [Int16](https://docs.microsoft.com/en-us/dotnet/api/system.int16)<br>
The time.

### **persianDateTime(Int32, Int32)**

Initializes a new instance of the PersianDateTime class to the specified persian date and time.

```csharp
public persianDateTime(int persianDate, int time)
```

#### Parameters

`persianDate` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The persian date.

`time` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The time.

### **persianDateTime(Int32, Int32, Int32)**

Initializes a new instance of the PersianDateTime class to the specified year, month, and day.

```csharp
public persianDateTime(int year, int month, int day)
```

#### Parameters

`year` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The year (1 through 9999).

`month` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The month (1 through 12).

`day` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The day (1 through the number of days in month).

### **persianDateTime(Int32, Int32, Int32, Int32, Int32, Int32)**

Initializes a new instance of the PersianDateTime class to the specified year, month, day, hour, minute, and second.

```csharp
public persianDateTime(int year, int month, int day, int hour, int minute, int second)
```

#### Parameters

`year` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The year (1 through 9999).

`month` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The month (1 through 12).

`day` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The day (1 through the number of days in month).

`hour` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The hours (0 through 23).

`minute` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The minutes (0 through 59).

`second` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The seconds (0 through 59).

## Methods

### **getMonthName(Int32)**

Returns the name of the specified month.

```csharp
public static string getMonthName(int month)
```

#### Parameters

`month` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
An integer that represents the month, and ranges from 1 through 12.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The name of the specified month.

### **getDayName(Int32)**

Returns the name of the specified day.

```csharp
public static string getDayName(int day)
```

#### Parameters

`day` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
An integer that represents the day, and ranges from 0 through 6.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The name of the specified day.

### **isLeapYear(Int32)**

Determines whether the specified year is a leap year. The number of days is 366 in a leap year.

```csharp
public static bool isLeapYear(int year)
```

#### Parameters

`year` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
An integer from 1 through 9378 that represents the year.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true if the specified year is a leap year; otherwise, false.

### **getDaysInYear(Int32)**

Returns the number of days in the specified year.

```csharp
public static int getDaysInYear(int year)
```

#### Parameters

`year` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
An integer from 1 through 9378 that represents the year.

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of days in the specified year. The number of days is 365 in a common year or 366 in a leap year.

### **getDaysInMonth(Int32, Int32)**

Returns the number of days in the specified month of the specified year.

```csharp
public static int getDaysInMonth(int year, int month)
```

#### Parameters

`year` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
An integer from 1 through 9378 that represents the year.

`month` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
An integer that represents the month, and ranges from 1 through 12.

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of days in the specified month of the specified year.

### **parse(String)**

Converts the specified string representation of a date to its PersianDateTime equivalent.

```csharp
public static persianDateTime parse(string persianDate)
```

#### Parameters

`persianDate` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A string containing a date to convert.

#### Returns

[persianDateTime](./fast.types.persiandatetime)<br>

### **parse(String, String)**

Converts the specified string representation of a date and time to its PersianDateTime equivalent.

```csharp
public static persianDateTime parse(string persianDate, string time)
```

#### Parameters

`persianDate` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A string containing a date to convert.

`time` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A string containing a time to convert.

#### Returns

[persianDateTime](./fast.types.persiandatetime)<br>

### **isLeapYear()**

Determines whether the year represented by this instance is a leap year. The number of days is 366 in a leap year.

```csharp
public bool isLeapYear()
```

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true if the year represented by this instance is a leap year; otherwise, false.

### **getWeekOfYear(CalendarWeekRule)**

Returns the week of the year that includes the date represented by this instance.

```csharp
public int getWeekOfYear(CalendarWeekRule rule)
```

#### Parameters

`rule` [CalendarWeekRule](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.calendarweekrule)<br>
An enumeration value that defines a calendar week.

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
A positive integer that represents the week of the year that includes the date represented by this instance.

### **addSeconds(Double)**

Returns a new PersianDateTime that adds the specified number of seconds to the value of this instance.

```csharp
public persianDateTime addSeconds(double value)
```

#### Parameters

`value` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>
A number of whole and fractional seconds. The value parameter can be negative or positive.

#### Returns

[persianDateTime](./fast.types.persiandatetime)<br>
An object whose value is the sum of the date and time represented by this instance and the number of seconds represented by value.

### **addMinutes(Double)**

Returns a new PersianDateTime that adds the specified number of minutes to the value of this instance.

```csharp
public persianDateTime addMinutes(double value)
```

#### Parameters

`value` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>
A number of whole and fractional minutes. The value parameter can be negative or positive.

#### Returns

[persianDateTime](./fast.types.persiandatetime)<br>
An object whose value is the sum of the date and time represented by this instance and the number of minutes represented by value.

### **addHours(Double)**

Returns a new PersianDateTime that adds the specified number of hours to the value of this instance.

```csharp
public persianDateTime addHours(double value)
```

#### Parameters

`value` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>
A number of whole and fractional hours. The value parameter can be negative or positive.

#### Returns

[persianDateTime](./fast.types.persiandatetime)<br>
An object whose value is the sum of the date and time represented by this instance and the number of hours represented by value.

### **addYears(Int32)**

Returns a new PersianDateTime that adds the specified number of years to the value of this instance.

```csharp
public persianDateTime addYears(int value)
```

#### Parameters

`value` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
A number of years. The value parameter can be negative or positive.

#### Returns

[persianDateTime](./fast.types.persiandatetime)<br>
An object whose value is the sum of the date and time represented by this instance and the number of years represented by value.

### **addMonths(Int32)**

Returns a new PersianDateTime that adds the specified number of months to the value of this instance.

```csharp
public persianDateTime addMonths(int months)
```

#### Parameters

`months` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
A number of months. The months parameter can be negative or positive.

#### Returns

[persianDateTime](./fast.types.persiandatetime)<br>
An object whose value is the sum of the date and time represented by this instance and months.

### **addDays(Double)**

Returns a new PersianDateTime that adds the specified number of days to the value of this instance.

```csharp
public persianDateTime addDays(double value)
```

#### Parameters

`value` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>
A number of whole and fractional days. The value parameter can be negative or positive.

#### Returns

[persianDateTime](./fast.types.persiandatetime)<br>
An object whose value is the sum of the date and time represented by this instance and the number of days represented by value.

### **add(TimeSpan)**

Returns a new PersianDateTime that adds the value of the specified System.TimeSpan to the value of this instance.

```csharp
public persianDateTime add(TimeSpan value)
```

#### Parameters

`value` [TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>
A positive or negative time interval.

#### Returns

[persianDateTime](./fast.types.persiandatetime)<br>
An object whose value is the sum of the date and time represented by this instance and the time interval represented by value.

### **toDateTime()**

Returns a System.DateTime object that is set to the date and time represented by this instance.

```csharp
public DateTime toDateTime()
```

#### Returns

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
A System.DateTime object that is set to the date and time represented by this instance

### **toInt()**

Converts the date represented by this instance to an equivalent 32-bit signed integer.

```csharp
public int toInt()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
n 32-bit signed integer equivalent to the date represented by this instance.

### **ToString()**

Converts the value of the current PersianDateTime object to its equivalent string representation.

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A string representation of the value of the current PersianDateTime object.

### **ToString(String)**

Converts the value of the current PersianDateTime object to its equivalent string representation using the specified format.

```csharp
public string ToString(string format)
```

#### Parameters

`format` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A custom date and time format string.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A string representation of value of the current PersianDateTime object as specified by format.

### **ToString(persianDateTimeFormat)**

Converts the value of the current PersianDateTime object to its equivalent string representation using the specified format.

```csharp
public string ToString(persianDateTimeFormat format)
```

#### Parameters

`format` [persianDateTimeFormat](./fast.types.persiandatetimeformat)<br>
A persian date and time format string.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A string representation of value of the current PersianDateTime object as specified by format.

### **GetHashCode()**

Returns the hash code for this instance.

```csharp
public int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
A 32-bit signed integer hash code.

### **Equals(Object)**

Returns a value indicating whether this instance is equal to a specified object.

```csharp
public bool Equals(object value)
```

#### Parameters

`value` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
An object to compare to this instance.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true if value is an instance of PersianDateTime and equals the value of this instance; otherwise, false.

### **Equals(persianDateTime)**

Returns a value indicating whether this instance is equal to the specified PersianDateTime instance.

```csharp
public bool Equals(persianDateTime value)
```

#### Parameters

`value` [persianDateTime](./fast.types.persiandatetime)<br>
A PersianDateTime instance to compare to this instance.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true if the value parameter equals the value of this instance; otherwise, false.

---

[`< Back`](./)
