[`< Back`](./)

---

# loggerConfiguration

Namespace: FAST.Logging

The configuration for FAST logging mechanism

```csharp
public class loggerConfiguration : loggerConfigurableParametersBase
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [loggerConfigurableParametersBase](./fast.logging.loggerconfigurableparametersbase) → [loggerConfiguration](./fast.logging.loggerconfiguration)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Fields

### **enableDebug**

True (default) to enable debug

```csharp
public bool enableDebug;
```

### **enableTrace**

True (default) to enable trace

```csharp
public bool enableTrace;
```

### **loggerRoutes**

Dictionary indeing levels and logging engines

```csharp
public Dictionary<levels, List<loggerEngines>> loggerRoutes;
```

### **slotOfFastTelemetry**

Number of special slot for Fast Telemetry Service

```csharp
public static int slotOfFastTelemetry;
```

### **defaultWarningSource**

```csharp
public string defaultWarningSource;
```

### **defaultErrorSource**

```csharp
public string defaultErrorSource;
```

### **defaultFatalSource**

```csharp
public string defaultFatalSource;
```

### **ignoreEmptyMessages**

```csharp
public bool ignoreEmptyMessages;
```

### **defaultMessageFormat**

```csharp
public string defaultMessageFormat;
```

### **defaultDatestampFormat**

```csharp
public string defaultDatestampFormat;
```

### **abilities**

```csharp
public List<string> abilities;
```

## Properties

### **hasConsoleRedirectionToFile**

True if there is a console redirection to a file

```csharp
public bool hasConsoleRedirectionToFile { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **logOnBothFileAndConsole**

If true and if a console redirection is action, will write in both console and the file

```csharp
public bool logOnBothFileAndConsole { get; private set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isConfigurationLocked**

True if the configuration is locked

```csharp
public bool isConfigurationLocked { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **loggerConfiguration()**

Constructor without parameters

```csharp
public loggerConfiguration()
```

### **loggerConfiguration(loggerConfigurableParametersBase)**

Constructor with parameters model

```csharp
public loggerConfiguration(loggerConfigurableParametersBase parameter)
```

#### Parameters

`parameter` [loggerConfigurableParametersBase](./fast.logging.loggerconfigurableparametersbase)<br>
The parameters model

## Methods

### **slot(SByte, Ilogger)**

Get an adapter based on the slot

```csharp
public IloggerAdapter slot(sbyte slot, Ilogger requestingLogger)
```

#### Parameters

`slot` [SByte](https://docs.microsoft.com/en-us/dotnet/api/system.sbyte)<br>
Slot number

`requestingLogger` [Ilogger](./fast.logging.ilogger)<br>
Optional, The requesting Ilogger instance

#### Returns

[IloggerAdapter](./fast.logging.iloggeradapter)<br>
IloggerAdapter, the adapter

### **lockConfiguration()**

Lock the configuration, do not permit further changes

```csharp
public loggerConfiguration lockConfiguration()
```

#### Returns

[loggerConfiguration](./fast.logging.loggerconfiguration)<br>
The configurator itself

### **addRoute(levels, loggerEngines)**

Add/enable a routing output for specific level

```csharp
public loggerConfiguration addRoute(levels level, loggerEngines engine)
```

#### Parameters

`level` [levels](./fast.logging.levels)<br>
The level of logging

`engine` [loggerEngines](./fast.logging.loggerengines)<br>
The output engine

#### Returns

[loggerConfiguration](./fast.logging.loggerconfiguration)<br>
The configurator itself

### **addRoute(loggerEngines)**

Add/enable a new routing for logging output

```csharp
public loggerConfiguration addRoute(loggerEngines engine)
```

#### Parameters

`engine` [loggerEngines](./fast.logging.loggerengines)<br>
The output engine

#### Returns

[loggerConfiguration](./fast.logging.loggerconfiguration)<br>
The configurator itself

### **bindAdapter(SByte, IloggerAdapter)**

Bind and adapter to the logger by creating additional routing output handler
 There are 3 slots for adapters

```csharp
public loggerConfiguration bindAdapter(sbyte slot, IloggerAdapter adapter)
```

#### Parameters

`slot` [SByte](https://docs.microsoft.com/en-us/dotnet/api/system.sbyte)<br>
The slot number 1 to 3

`adapter` [IloggerAdapter](./fast.logging.iloggeradapter)<br>
The adapter, instance of a class implementing the IloggerAdapter interface

#### Returns

[loggerConfiguration](./fast.logging.loggerconfiguration)<br>
The configurator itself

### **setParameters(loggerConfigurableParametersBase)**

Set confiuration parameters based on model

```csharp
public loggerConfiguration setParameters(loggerConfigurableParametersBase par)
```

#### Parameters

`par` [loggerConfigurableParametersBase](./fast.logging.loggerconfigurableparametersbase)<br>
Configuration model

#### Returns

[loggerConfiguration](./fast.logging.loggerconfiguration)<br>
The configurator itself

### **redirectConsoleToFile(String, String, Boolean)**

```csharp
public loggerConfiguration redirectConsoleToFile(string folderPath, string fileName, bool writeInBothFileAndConsole)
```

#### Parameters

`folderPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`fileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`writeInBothFileAndConsole` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[loggerConfiguration](./fast.logging.loggerconfiguration)<br>

### **restoreConsoleRedirection()**

Restores the console to file (output, errors) redirection

```csharp
public void restoreConsoleRedirection()
```

### **writeLineToOriginalConsole(String)**

Write a line to the original console when it is redirected to a file

```csharp
public void writeLineToOriginalConsole(string line)
```

#### Parameters

`line` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
