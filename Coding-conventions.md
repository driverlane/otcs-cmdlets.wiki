### Output  

If it's an add/create type cmdlet, output the new id number as an integer. I've avoided outputting the complex object types, as I think it makes sense to use relatively primitive data types at the command line. That way results can be piped into other commands.

For update/delete type cmdlets, output the id number as the first element in a string that shows the status, e.g. 
```
String message = String.Format("{0} - Attribute updated", thisNode);
WriteObject(message);
```
This way, if you're using a data set input, you can pipe the output to a text file to give you a log of the changes.

### Errors

If it's an error in the begin or end processing methods throw a terminating error. 

If it's an error in the process record area output the log message first and then write the error. Don't throw terminating errors in the process record area as someone may be piping a data set to the cmdlet and that will cancel processing of the remaining data.

An example for an add/create cmdlet:
```
String message = String.Format("{0} - item NOT created. ERROR: {1}", Name, e.Message);
WriteObject(message);
ErrorRecord err = new ErrorRecord(e, "AddCSProjectWorkspaceCommand", ErrorCategory.NotSpecified, this);
WriteError(err);

```

And for an update/remove cmdlet:
```
String message = String.Format("{0} - Attribute NOT updated. ERROR: {1}", thisNode, e.Message);
WriteObject(message);
ErrorRecord err = new ErrorRecord(e, "AddCSClassificationsCommand", ErrorCategory.NotSpecified, this);
WriteError(err);
```

### Recursion

Add recursion to update/remove cmdlets where it makes sense. Have a look at any of the cmdlets with it for the pattern.