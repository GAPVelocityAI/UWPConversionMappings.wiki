# ReplaceParameterDeclarationType Code Action

### Usage

```xml
<map:ReplaceParameterDeclarationType Position="PARAMETER-POSITION">
    C#-CLASS-NAME
</map:ReplaceParameterDeclarationType>
```

### Description

This code mapping action changes the declaration of the current event handler by replacing the type of the parameter specified by the `Position` property.

This mapping action can only be used as part of a `EventDecl` code mapping.


### Properties

| ​Property            |   ​Usage                       |   ​Description
|---------------------|-------------------------------|------------------
| Position            | ​Required                      | A zero-based index indicating the parameter to change the type to
| NewTypeName         | Required​ / Content property   | The full name of the type to replace current parameter declaration


### Examples

We want to write a mapping that converts the event handlers of the `System.Windows.Controls.Slider.ValueChanged` event to its UWP equivalent.

**--Windows Phone 8 Silverlight--**
```csharp
void RegisterHandler()
{
  aSlider.ValueChanged += aSlider_ValueChanged;
}

void aSlider_ValueChanged(object sender, RoutedPropertyChangedEventArgs<double> e)
{
   valueToStore =  e.NewValue;
}
```

We want to convert this:

**-- Windows UWP --**

```csharp
void Moo()
{
    aSlider.ValueChanged += aSlider_ValueChanged;
}

void aSlider_ValueChanged(object sender, Windows.UI.Xaml.Controls.Primitives.RangeBaseValueChangedEventArgs e)
{
    valueToStore = e.NewValue;
}
```

In order to change the parameter type of the event handler we can write the following mapping:

```xml
<MapUnit xmlns="clr-namespace:Mobilize.Mappers.Extensibility.Core;assembly=ExtensibleMappers"
         xmlns:map="clr-namespace:Mobilize.Mappers.Extensibility.Code;assembly=ExtensibleMappers">
  <MapUnit.Elements>
    <map:CodeMapPackage Type="System.Windows.Controls.Slider">
      <map:CodeMapPackage.Maps>
        ...
        <map:CodeMap Kind="EventDecl" MemberName="ValueChanged">
          <map:CodeMap.Action>
              <map:ReplaceParameterDeclarationType Position="1">
                Windows.UI.Xaml.Controls.Primitives.RangeBaseValueChangedEventArgs
              </map:ReplaceParameterDeclarationType>
          </map:CodeMap.Action>
       </map:CodeMap>
       ...
      </map:CodeMapPackage.Maps>
    </map:CodeMapPackage>
  </MapUnit.Elements>
</MapUnit>
```


### Notes

- This mapping action only a applies to `CodeMap`s of kind `EventDecl`.
