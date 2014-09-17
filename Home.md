[List of cmdlets](./cmdlets-list)

### Using with CSV
Info on piping the output of a CSV to a cmdlet [here](http://technet.microsoft.com/en-us/library/hh849891.aspx). It assumes everything is a string, so you can find some pointers on mangling types [here](http://stackoverflow.com/questions/16646855/powershell-how-to-use-import-csv-for-switchparameter).

If you're going to add your own cmdlets, please look at the [conventions](./Coding-conventions)

### Version history

**1.0.4**  
* Added Add-CSDocument

**1.0.3**  
* Added recursion on Add-CSRMClassification

**1.0.2**  
* Added Add-CSPhysItem
* Added Add-CSPhysContainer
* Added Add-CSPhysBox
* Added some more system tests