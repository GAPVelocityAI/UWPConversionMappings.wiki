# RemoveCurrentStatement Code Mapping Action


### Usage

```xml
 <map:RemoveCurrentStatement/>
```

### Description

Removes the statement where the current expression is contained.

### Properties

**No properties**

### Example

In this example we remove the statement where the call to an artificial class is made.

```xml
<MapUnit xmlns="clr-namespace:Mobilize.Mappers.Extensibility.Core;assembly=ExtensibleMappers"
         xmlns:map="clr-namespace:Mobilize.Mappers.Extensibility.Code;assembly=ExtensibleMappers">
	<MapUnit.Elements>
		<map:CodeMapPackage Type="MyNamespace.MyClass">
			<map:CodeMapPackage.Maps>
				<map:CodeMap Kind="Call" MemberName="Foo">
          <map:RemoveCurrentStatement/>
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

System.Diagnostics.WriteLine("end");
```


### Notes

- Use this mapping action only when it's safe to remove the code
- Prefer the [Comment Out Mapping Action](Comment Out Mapping Action)
