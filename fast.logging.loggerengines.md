[`< Back`](./)

---

# loggerEngines

Namespace: FAST.Logging

Available logging engines

```csharp
public enum loggerEngines
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → [loggerEngines](./fast.logging.loggerengines)<br>
Implements [IComparable](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable), [ISpanFormattable](https://docs.microsoft.com/en-us/dotnet/api/system.ispanformattable), [IFormattable](https://docs.microsoft.com/en-us/dotnet/api/system.iformattable), [IConvertible](https://docs.microsoft.com/en-us/dotnet/api/system.iconvertible)

## Fields

| Name | Value | Description |
| --- | --: | --- |
| doNotLog | 0 | Do nothing engine, do not log |
| console | 1 | Log on console ouput |
| diagnostics | 5 | Log to diagnostics service System.Diagnostics.Debug.WriteLine() will be used |
| fastTelemetry | 6 | FAST Services, Telemetry Controller |
| otherSlot1 | 2 | Runtime slot 1 |
| otherSlot2 | 3 | Runtime slot 2 |
| otherSlot3 | 4 | Runtime slot 3 |

---

[`< Back`](./)
