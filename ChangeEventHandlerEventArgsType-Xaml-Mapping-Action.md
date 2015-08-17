# ChangeEventHandlerEventArgsType Xaml Mapping Action


### Description

This action is used assuming that the current property refers to an event handler.

The action will change the C# code behind by replacing the type of the second argument of the event handler. This argument is commonly known as the "event argument".


### Properties

| Property             | ​Usage     | ​Description
|----------------------|-----------|-----------------------------------
| ​NewEventArgsTypeName |  ​Required | The name of the type to be used as the type of the second argument of the event handler.



### Examples

One example where changing the type of the *event arguments* object is required is the conversion from [UIElement.Tap event](https://msdn.microsoft.com/en-us/library/system.windows.uielement.tap.aspx) to [UIElement.Tapped](https://msdn.microsoft.com/en-us/library/windows/apps/windows.ui.xaml.uielement.tapped) .

For example given the following code:

**--Windows Phone Silverlight 8 XAML--**
```xml
...
<Button Tap="MyHandler"/>
...
```
The code behind could look like this:

**--Windows Phone Silverlight 8 C#--**
```csharp
...
void MyHandler(object sender, GestureEventArgs args)
{
  ...
}
...
```

We can write the mapping using the `ChangeEventHandlerEventArgsType` code action as follows:

```xml
<xmap:XamlMap Kind="Property" PropertyName="Tap">
  <xmap:XamlMap.Action>
    <xmap:ActionSequence>
      <xmap:ChangeEventHandlerEventArgsType NewEventArgsTypeName="Windows.UI.Xaml.Input.TappedRoutedEventArgs" />
      <xmap:RenameProperty NewPropertyLocalName="Tapped" />
    </xmap:ActionSequence>
  </xmap:XamlMap.Action>
</xmap:XamlMap>
```

Applying the mapping above will generate the following code:


**--Windows UWP XAML--**
```xml
...
<Button Tapped="MyHandler"/>
...
```
The code behind could look like this:

**--Windows UWP C#--**
```csharp
...
void MyHandler(object sender, Windows.UI.Xaml.Input.TappedRoutedEventArgs args)
{
  ...
}
...
```

### Notes


1. The value of the 'NewEventArgsTypeName' attribute must be a valid C# type name.
2. If the value of the ​'NewEventArgsTypeName' has generic parameters then the following must be considered
      - If the property is specified using the attribute syntax the `&gt;` and `&lt;` entities must be used. For example:` NewEventArgsTypeName="MyTypes&lt;T&gt;"` .
      - If the property is specified using the element syntax, a CDATA section can be used to specify the value. For example:

```xml
<xmap:ChangeEventHandlerEventArgsType>
   <xmap:ChangeEventHandlerEventArgsType.NewEventArgsTypeName>
      <![CDATA[MyType<T>]]>
   </xmap:ChangeEventHandlerEventArgsType.NewEventArgsTypeName>
</xmap:ChangeEventHandlerEventArgsType>
```
