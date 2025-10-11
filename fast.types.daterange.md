[`< Back`](./)

---

# dateRange

Namespace: FAST.Types

```csharp
public class dateRange
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [dateRange](./fast.types.daterange)

## Properties

### **from**

```csharp
public DateTime from { get; set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **to**

```csharp
public DateTime to { get; set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **toEndOfMonth**

```csharp
public DateTime toEndOfMonth { get; set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **fromBeginOfMonth**

```csharp
public DateTime fromBeginOfMonth { get; set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **toEndOfYear**

```csharp
public DateTime toEndOfYear { get; set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **fromBeginOfYear**

```csharp
public DateTime fromBeginOfYear { get; set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

## Constructors

### **dateRange()**

```csharp
public dateRange()
```

### **dateRange(DateTime, DateTime)**

```csharp
public dateRange(DateTime from, DateTime to)
```

#### Parameters

`from` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

`to` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **dateRange(DateTime)**

```csharp
public dateRange(DateTime from)
```

#### Parameters

`from` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

## Methods

### **eachDay()**

```csharp
public IEnumerable<DateTime> eachDay()
```

#### Returns

[IEnumerable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **isBetween(DateTime)**

```csharp
public bool isBetween(DateTime date)
```

#### Parameters

`date` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

---

[`< Back`](./)
