# RemoveParameter Code Mapping Action

### Usage

```xml
<map:RemoveParameter Position="INDEX-OF-PARAMETER-TO-REMOVE"/>
```

### Description

This code mapping action removes a parameter from a event handler method declaration.

### Properties

| ​Property  |  ​Usage       |  ​Description
|-----------|--------------|-------------------
|Position   | Required     | The position of the argument to remove



### Example

In the following example we modify an event handler of the [Contacts.SearchCompleted](https://msdn.microsoft.com/en-US/library/windows/apps/microsoft.phone.userdata.contacts.searchcompleted.aspx) event to be complatible with a [Task.ContinueWith](https://msdn.microsoft.com/en-us/library/dd270696.aspx) call.

**-- Windows Phone 8 Silverlight --**
```csharp
public void SearchInContacts()
{
    var contacts = new Contacts();
    contacts.SearchCompleted += contacts_SearchCompleted;
    contacts.SearchAsync(searchFilter, filterKind, null);
}

void contacts_SearchCompleted(object sender, ContactsSearchEventArgs e)
{
    foreach(var result in e.Results)
    {
        System.Diagnostics.Debug.WriteLine(result.DisplayName);
    }
}
```

The code that we want to get is the following:

**-- Windows UWP --**
```csharp
public async void SearchInContacts()
{
    var contacts = await Windows.ApplicationModel.Contacts.ContactManager.RequestStoreAsync();
    //contacts.SearchCompleted += contacts_SearchCompleted;
    ;
    (contacts.GetContactReader(
        new Windows.ApplicationModel.Contacts.ContactQueryOptions(searchFilter, filterKind))
        .ReadBatchAsync())
            .AsTask()
            .ContinueWith(contacts_SearchCompleted,
                            System.Threading.Tasks.TaskScheduler.FromCurrentSynchronizationContext());
}

void contacts_SearchCompleted(System.Threading.Tasks.Task<Windows.ApplicationModel.Contacts.ContactBatch> sender)
{
    var e = sender.Result;
    foreach ( var result in e.Contacts )
    {
    System.Diagnostics.Debug.WriteLine(result.DisplayName);
    }
}

```


Here's the mapping to do this change

```xml
<MapUnit xmlns="clr-namespace:Mobilize.Mappers.Extensibility.Core;assembly=ExtensibleMappers"
         xmlns:map="clr-namespace:Mobilize.Mappers.Extensibility.Code;assembly=ExtensibleMappers">
  <MapUnit.Elements>
    <map:CodeMapPackage Type="Microsoft.Phone.UserData.Contacts">
      <map:CodeMapPackage.Maps>
        ...
        <map:CodeMap Kind="EventDecl" MemberName="SearchCompleted">
          <map:ActionSequence>
            <map:ReplaceParameterDeclarationType Position="0">
              <![CDATA[System.Threading.Tasks.Task<Windows.ApplicationModel.Contacts.ContactBatch>]]>
            </map:ReplaceParameterDeclarationType>
            <map:ReplaceParameterValue Position="1">
              $parameter0Name.Result
            </map:ReplaceParameterValue>
            <map:RemoveParameter Position="1"/>
          </map:ActionSequence>
        </map:CodeMap>
        ...
      </map:CodeMapPackage.Maps>

      ...
    </map:CodeMapPackage>
  </MapUnit.Elements>
</MapUnit>
```

Part of the operations we want to perform is to remove the second argument from the current event handler and reuse its variable name (to avoid changes to the event handler body).


### Notes

- This code mapping action only works with `CodeMap`s of type `EventDecl`
