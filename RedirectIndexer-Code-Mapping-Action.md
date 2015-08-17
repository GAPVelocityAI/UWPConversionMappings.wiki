# RedirectIndexer Code Mapping Action


### Usage

```xml
<map:RedirectIndexer ToProperty="PROPERTY-NAME" />
```

### Description

Replaces references to an indexer property with an indexer of an inner property.

For example it can change from `A["X"]` to `A.B["X"]` .

### Properties


| ​Property      |   ​Usage   |  ​Description
|---------------|-----------|--------------------
| ToProperty    | Required  | Indicates the name of the inner property to redirect the call to


### Example


Say that we want to replace the `System.IO.IsolatedStorage.IsolatedStorageSettings[]` method calls to call to the `Windows.Storage.ApplicationDataContainer.Values[]` indexer.

The mapping for this scenario looks like this;

```xml
<?xml version="1.0" encoding="utf-8"?>

<MapUnit xmlns="clr-namespace:Mobilize.Mappers.Extensibility.Core;assembly=ExtensibleMappers"
         xmlns:map="clr-namespace:Mobilize.Mappers.Extensibility.Code;assembly=ExtensibleMappers">
  <MapUnit.Elements>
    <map:CodeMapPackage Type="System.IO.IsolatedStorage.IsolatedStorageSettings">
      <map:CodeMapPackage.Maps>
        ...
        <map:CodeMap Kind="ElementAccess">
          <map:CodeMap.Action>
            <map:RedirectIndexer ToProperty="Values" />
          </map:CodeMap.Action>
        </map:CodeMap>
        ...
      </map:CodeMapPackage.Maps>
     </map:CodeMapPackage>
  </MapUnit.Elements>
</MapUnit>
```




### Notes

- This mapping action only works on `CodeMap`s of kind `ElementAccess`.
