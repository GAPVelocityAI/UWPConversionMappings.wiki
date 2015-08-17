# Writing code mappings  

Mappings are used to specify the way a Windows Phone Silverlight  API is converted to a Windows UWP API.

These mappings are specified for each source property, method, event or class to be converted to the target platform.

Code mappings are applied to C# source code. These mappings can be written using XAML files with .MAP extension.

Here's an example of a basic map file.

``` xml
<MapUnit xmlns="clr-namespace:Mobilize.Mappers.Extensibility.Core;assembly=ExtensibleMappers"
         xmlns:map="clr-namespace:Mobilize.Mappers.Extensibility.Code;assembly=ExtensibleMappers">
  <MapUnit.Elements>
    <map:CodeMapPackage Type="Windows.Phone.Speech.Recognition.SpeechRecognizerUISettings">
      <map:CodeMapPackage.Maps>
        <map:CodeMap Kind="Type">
          <map:ReplaceClassUsage NewNamespace="Windows.Media.SpeechRecognition"
                                 NewClassName="SpeechRecognizerUIOptions" />
        </map:CodeMap>
        <map:CodeMap Kind="MemberAccess" MemberName="ListenText">
          <map:ReplaceWithProperty NewProperty="AudiblePrompt" />
        </map:CodeMap>
        <map:CodeMap Kind="MemberAccess" MemberName="ReadoutEnabled">
          <map:ReplaceWithProperty NewProperty="IsReadBackEnabled" />
        </map:CodeMap>
      </map:CodeMapPackage.Maps>
    </map:CodeMapPackage>
  </MapUnit.Elements>
</MapUnit>
```


### MapUnit
sk
A mapping file contains a `MapUnit`. A map unit can have one or more `CodeMapPackage`.

### CodeMapPackage

A `CodeMapPackage` specify the operations uses of the members of one class. In the example above the `CodeMapPackage` is defined for the `Windows.Phone.Speech.Recognition.SpeechRecognizerUISettings` type . A CodeMapPackage contains a sequence of `CodeMap` elements.

### CodeMap

The `CodeMap` element specify the way a member of the `CodePackage` class is converted to the target element. The 'Kind' property of the CodeMap element specify the kind of element this mapping will process. The following list enumerates the kinds of elements that can be processed:
