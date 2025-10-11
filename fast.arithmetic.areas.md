[`< Back`](./)

---

# areas

Namespace: FAST.Arithmetic

```csharp
public static class areas
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [areas](./fast.arithmetic.areas)

## Methods

### **areaOfCircle(Double)**

Area of Circle is πr2. 
 value of pi is 3.14159 and r is the radius of the circle.

```csharp
public static double areaOfCircle(double radius)
```

#### Parameters

`radius` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

#### Returns

[Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

### **areaOfSquare(Double)**

Area of Square is side2. 
 Side * Side

```csharp
public static double areaOfSquare(double side)
```

#### Parameters

`side` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

#### Returns

[Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

### **areaOfRectangle(Double, Double)**

Area of Rectangle is L*W. 
 L is the length of one side and W is the width of one side

```csharp
public static double areaOfRectangle(double length, double width)
```

#### Parameters

`length` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

`width` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

#### Returns

[Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

### **areaOfTraingle(Double, Double)**

Area of Traingle is b*h/2. 
 b is base and h is height of traingle

```csharp
public static double areaOfTraingle(double baseOfTraingle, double heightOfTraingle)
```

#### Parameters

`baseOfTraingle` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

`heightOfTraingle` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

#### Returns

[Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

### **areaByCoordinates(geoCoordinate[])**

Calculate the area based on geo-coordinates 
 example of use:
 double area = GetArea(new GeoCoordinate[]{new GeoCoordinate(40.76822,-73.981567),new GeoCoordinate(40.76439,-73.97308),
 new GeoCoordinate(40.796787,-73.949398),new GeoCoordinate(40.800654,-73.958248),new GeoCoordinate(40.76822,-73.981567)});
 		Console.WriteLine(area/1000000 + " km^2");

```csharp
public static double areaByCoordinates(geoCoordinate[] coords)
```

#### Parameters

`coords` [geoCoordinate[]](./fast.arithmetic.geocoordinate)<br>

#### Returns

[Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

---

[`< Back`](./)
