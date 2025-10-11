[`< Back`](./)

---

# producerConsumerHub&lt;TData&gt;

Namespace: FAST.Data

```csharp
public class producerConsumerHub<TData> : IproducerConsumerHub`1
```

#### Type Parameters

`TData`<br>

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [producerConsumerHub&lt;TData&gt;](./fast.data.producerconsumerhub-1)<br>
Implements IproducerConsumerHub&lt;TData&gt;<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **tag**

```csharp
public string tag { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **producerConsumerHub()**

```csharp
public producerConsumerHub()
```

## Methods

### **produceAsync(TData)**

```csharp
public Task produceAsync(TData data)
```

#### Parameters

`data` TData<br>

#### Returns

[Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task)<br>

### **consumeAsync()**

```csharp
public Task<TData> consumeAsync()
```

#### Returns

Task&lt;TData&gt;<br>

---

[`< Back`](./)
