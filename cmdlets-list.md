[Open-CSConnection](cmdlets-list#Open-CSConnection), [ConvertTo-EncryptedPassword](cmdlets-list#ConvertTo-EncryptedPassword), [Add-CSClassifications](cmdlets-list#ConvertTo-EncryptedPassword), [Add-CSFolder](cmdlets-list#Add-CSFolder), [Add-CSProjectWorkspace](cmdlets-list#Add-CSProjectWorkspace), [Add-CSRMClassification](cmdlets-list#Add-CSRMClassification), [Add-CSUser](cmdlets-list#Add-CSUser), [Remove-CSUser](cmdlets-list#Remove-CSUser), [Remove-CSNode](cmdlets-list#Remove-CSNode)

### Open-CSConnection
Simple Content Server based login, no OTDS or single sign-in support.

Parameters:
- Username **mandatory**
- Password **mandatory**
- ServicesDirectory, e.g. http://server.domain/cws/ **mandatory**

### Add-CSFolder
Creates a folder. Just support for naming at the moment.

Parameters:
- Name **mandatory**
- ParentID **mandatory**

### Add-CSProjectWorkspace
Creates a project workspace.

Parameters:
- Name **mandatory**
- ParentID **mandatory**
- TemplateID optional

### Add-CSUser
Creates a user

Parameters:
- Login **mandatory**
- DepartmentGroupID **mandatory** 1001 is DefaultGroup
- Password optional
- FirstName optional
- MiddleName optional
- LastName optional
- Email optional
- Fax optional
- OfficeLocation optional
- Phone optional
- Title optional

### Remove-CSUser
Deletes a user. Can't find a disable function in the API.

Parameters:
- UserID **mandatory**

### Remove-CSNode
Deletes most Content Server objects

Parameters:
- NodeID **mandatory**

### Add-CSClassifications
Adds the specified list of classification IDs to the specified item.

Parameters:
- NodeID **mandatory**
- ClassificationIDs **mandatory** - array of long integers, e.g. -ClassificationIDs @(123456,234567,345678)

### Add-CSRMClassification
Adds an RM classification to the specified item.

Parameters:
- NodeID **mandatory**
- RMClassificationID **mandatory**

### ConvertTo-EncryptedPassword
Outputs an encrypted version of a password when you want to store your password in a script

Parameters:
- Password **mandatory**