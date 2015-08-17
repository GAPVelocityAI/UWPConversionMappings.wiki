# Common problems when writing mappings  
  

### UNDER CONSTRUCTION


### Use of invalid XML characters



Be careful not to special Xml characters in property values. This is common when using "<", ">", "&" inside the [ReplaceWithTemplate Code Action](ReplaceWithTemplate Code Action) .

In this context it is recommended to use CDATA sections ( https://en.wikipedia.org/wiki/CDATA ) .
