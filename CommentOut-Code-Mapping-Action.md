# CommentOut Code Mapping Action


### Usage


```xml
<map:CommentOut />
```


### Description

Comments out the statement where the current statement is located.

### Properties

**No properties**

### Example


In this example we comment out the statement where the call to a method of an artificial class is being made.

```xml
<MapUnit xmlns="clr-namespace:Mobilize.Mappers.Extensibility.Core;assembly=ExtensibleMappers"
         xmlns:map="clr-namespace:Mobilize.Mappers.Extensibility.Code;assembly=ExtensibleMappers">
  <MapUnit.Elements>
    <map:CodeMapPackage Type="MyNamespace.MyClass">
      <map:CodeMapPackage.Maps>
        <map:CodeMap Kind="Call" MemberName="Foo">
          <map:CommentOut/>
        </map:CodeMap>
     </map:CodeMapPackage.Maps>
  </MapUnit.Elements>
</MapUnit>
```

Given the following code:

```csharp
MyNamespace.MyClass myClass = new MyNamespace.MyClass();

System.Diagnostics.WriteLine("start");
myClass.Foo(1,2,3);
System.Diagnostics.WriteLine("end");
```

This mapping action will do the following change:

```csharp
MyNamespace.MyClass myClass = new MyNamespace.MyClass();

System.Diagnostics.WriteLine("start");
//  myClass.Foo(1,2,3);
System.Diagnostics.WriteLine("end");
```


### Notes
