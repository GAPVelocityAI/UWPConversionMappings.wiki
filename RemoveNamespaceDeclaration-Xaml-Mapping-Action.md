# RemoveNamespaceDeclaration Xaml Mapping Action  

### Description

Removes an Xml/Xaml namespace declaration from the current element.

### Properties

| ​Property                |  ​Usage       |  ​Description
|-------------------------|--------------|-------------------
|​​NamespaceDeclarationValue| ​Optional     | ​The new XML namespace to be removed

### Example

The following example removes the namespace declaration for the Windows Phone Toolkit

```xml
  <xmap:RemoveNamespaceDeclaration NamespaceDeclarationValue="clr-namespace: Microsoft.Phone.Controls;assembly=Microsoft.Phone.Controls.Toolkit" />
```
