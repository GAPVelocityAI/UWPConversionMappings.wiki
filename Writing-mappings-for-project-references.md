#  Writing mappings for project references  

A Windows Phone Silverlight project may contain references to other assemblies that either need to be removed or changed to another reference.

For example if we want to remove the reference to the **Microsoft.Phone.Control.Maps.dll** assembly .


![mapsref](images/mapsreference.jpg)

When converting this application the resulting project will have a reference to the same assembly (now missing):


![missing assembly ref](images/missingmapsreference.jpg)


To remove this reference as part of the migration process we can add a .refmap file to the %LOCALAPPDATA%\Mobilize.NET\Mappings directory. We can name this file **Maps.refmap** .


 ```xml
<ReferenceMap Id="Microsoft.Phone.Controls"
              xmlns="clr-namespace:Mobilize.Mappers.Extensibility.Projects;assembly=ExtensibleMappers">
	<ReferenceMap.Obsolete>
		<Assembly Name="Microsoft.Phone.Controls.Maps" />
	</ReferenceMap.Obsolete>
</ReferenceMap>
```
