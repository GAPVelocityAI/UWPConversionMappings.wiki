# PropertyUsesStaticResource Xaml Mapping Condition


### Description


Succeeds if the value of the current property contains a reference to a static resource with the given name.

Static resources are commonly used to refer to predefined theme resources. For example:

```xml
<Border Background="{StaticResource PhoneAccentBrush}">...</Border>
```

In this case the referenced static resource is “PhoneAccentBrush”. If we want to verify if the Background property uses the “PhoneAccentBrush” we can write the following condition:
```xml
<xmap:PropertyUsesStaticResource
         PropertyName="Background"
         StaticResourceName=" PhoneAccentBrush " />
```

### Properties

| Property            | ​Usage     | ​Description
|---------------------|-----------|-----------------
| ​Property            | ​Required  | ​The name of the property to check the value
| ​StaticResourceName  |  Required​ | The name of the static resource to check
| ​​PropertyNamespace   |  ​Optional | ​The new XML namespace of the property (may be used for attached properties)


### Example

**TODO**

### Notes

**TODO**
