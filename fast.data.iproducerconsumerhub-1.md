[`< Back`](./)

---

# IproducerConsumerHub&lt;T&gt;

Namespace: FAST.Data

Interface to implement the Producer Consumer Hub

```csharp
public interface IproducerConsumerHub<T>
```

#### Type Parameters

`T`<br>

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Properties

### **tag**

```csharp
public abstract string tag { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **consumeAsync()**

```csharp
Task<T> consumeAsync()
```

#### Returns

Task&lt;T&gt;<br>

### **produceAsync(T)**

```csharp
Task produceAsync(T data)
```

#### Parameters

`data` T<br>

#### Returns

[Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task)<br>

---

[`< Back`](./)
