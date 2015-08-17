# IsStringLiteralMatchingRegex Code Mapping Condition

### Description

Determines if the current element is a C# string literal that is a match of the specified regular expression.

### Properties


| ​Property      |   ​Usage                           |  ​Description
|---------------|-----------------------------------|--------------------
| Regex         | Required / Content property       | The regular expression to test


### Example

As part of the migration of the constructor of
[Microsoft.Phone.Shell.ApplicationBarIconButton]()
### Notes

- The regular expression will be tested only if the current element is a [C# string literal ](https://msdn.microsoft.com/en-us/library/aa691090.aspx)
- The start and end double quote will be removed from the text before testing the regular expression

This means that `^"` will only succeed if the first character of the string is `"`
