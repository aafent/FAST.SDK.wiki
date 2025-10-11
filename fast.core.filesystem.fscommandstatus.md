[`< Back`](./)

---

# fsCommandStatus

Namespace: FAST.Core.FileSystem

Status codes for file system commands.

```csharp
public enum fsCommandStatus
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → [fsCommandStatus](./fast.core.filesystem.fscommandstatus)<br>
Implements [IComparable](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable), [ISpanFormattable](https://docs.microsoft.com/en-us/dotnet/api/system.ispanformattable), [IFormattable](https://docs.microsoft.com/en-us/dotnet/api/system.iformattable), [IConvertible](https://docs.microsoft.com/en-us/dotnet/api/system.iconvertible)

## Fields

| Name | Value | Description |
| --- | --: | --- |
| success | 0 | The operation completed successfully. |
| notFound | -2 | A Not Found error occurred. |
| alreadyExists | -3 | The item already exists. |
| rootFileAccessProhibited | -4 | Access to the root file is prohibited. |
| emptyArgument | -5 | An argument was empty or null. |
| destinationDoesNotExists | -10 | An destination item does not exists, error occurred. |
| expectedFile | -11 | The item is not of the expected type (file or folder). |
| expectedFolder | -12 | The item is not of the expected type (file or folder). |

---

[`< Back`](./)
