# Writing mappings for 'using' directives  


The `using` namespace directives ( https://msdn.microsoft.com/en-us/library/zhdeatwt.aspx ) may need conversion too. For example if an C# file contains the following `using` declarations:

```csharp
...
using Microsoft.Phone.Controls.Maps;  
...
public class MyClass
{
  ...
}

```

Leaving the declaration above may produce compilation errors on the target project.

The UWP conversion tool provides a  mechanism to deal with the conversion of these elements.  Adding a ".nsmap" file with the following element will remove the directive shown above.

```xml
<NamespaceMappings xmlns="clr-namespace:Mobilize.Mappers.Extensibility.Namespaces;assembly=ExtensibleMappers">
  <Remove>Microsoft.Phone.Controls.Maps</Remove>
</NamespaceMappings>
```


Also this namespace can be replaced to another by using the `Replace` tag.

```xml
<NamespaceMappings xmlns="clr-namespace:Mobilize.Mappers.Extensibility.Namespaces;assembly=ExtensibleMappers">
  <Replace Old="Microsoft.Phone.Controls.Maps" New="Windows.UI.Xaml.Controls.Maps"/>
</NamespaceMappings>
```
