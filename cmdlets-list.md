**Connections**  
[Open-CSConnection](cmdlets-list#open-csconnection), [ConvertTo-EncryptedPassword](cmdlets-list#convertto-encryptedpassword)

**Core Objects**  
[Add-CSFolder](cmdlets-list#add-csfolder), [Add-CSDocument](cmdlets-list#add-csdocument), [Remove-CSNode](cmdlets-list#remove-csnode)  

**Collaboration Objects**  
[Add-CSProjectWorkspace](cmdlets-list#add-csprojectworkspace)

**Users and groups**  
[Add-CSUser](cmdlets-list#add-csuser), [Remove-CSUser](cmdlets-list#remove-csuser)  

**Classifications**  
[Add-CSClassifications](cmdlets-list#add-csclassifications)  

**Records Management**  
[Add-CSRMClassification](cmdlets-list#add-csrmclassification), [Set-CSFinaliseRecord](cmdlets-list#set-csfinaliserecord)  

**Physical Objects**  
[Add-CSPhysItem](cmdlets-list#add-csphysitem), [Add-CSPhysContainer](cmdlets-list#add-csphyscontainer), [Add-CSPhysBox](cmdlets-list#add-csphysbox), [Set-CSPhysObjToBox](cmdlets-list#set-csphysobjtobox) 

Parameters are optional unless mandatory is specified.

### Open-CSConnection
Simple Content Server based login, no OTDS or single sign-in support.

Parameters:
- Username **mandatory** string
- Password **mandatory** string
- ServicesDirectory **mandatory** string, e.g. http://server.domain/cws/ 

### Add-CSFolder
Creates a folder. Just support for naming at the moment.

Parameters:
- Name **mandatory** string
- ParentID **mandatory** integer

### Add-CSDocument
Creates a document. Just support for naming at the moment.

Parameters:
- Name **mandatory** string
- ParentID **mandatory** integer
- Document **mandatory** string - path to the document to upload

### Add-CSProjectWorkspace
Creates a project workspace.

Parameters:
- Name **mandatory** string
- ParentID **mandatory** integer
- TemplateID integer

### Add-CSUser
Creates a user

Parameters:
- Login **mandatory** string
- DepartmentGroupID **mandatory** integer, 1001 is DefaultGroup
- Password string
- FirstName string
- MiddleName string
- LastName string
- Email string
- Fax string
- OfficeLocation string
- Phone string
- Title string  
- LoginEnabled boolean  
- PublicAccessEnabled boolean  
- CreateUpdateUsers boolean  
- CreateUpdateGroups boolean  
- CanAdministerUsers boolean  
- CanAdministerSystem boolean 
 
### Remove-CSUser
Deletes a user. Can't find a disable function in the API.

Parameters:
- UserID **mandatory** integer

### Remove-CSNode
Deletes most Content Server objects

Parameters:
- NodeID **mandatory** integer

### Add-CSClassifications
Adds the specified list of classification IDs to the specified item.

Parameters:
- NodeID **mandatory** integer
- ClassificationIDs **mandatory** array of integers, e.g. -ClassificationIDs @(123456,234567,345678)

### Add-CSRMClassification
Adds an RM classification to the specified item.

Parameters:
- NodeID **mandatory** integer
- RMClassificationID **mandatory** integer
- Recurse switch, will apply the classification to all children object

### Set-CSFinaliseRecord
Finalises a classified item.

Parameters:
- NodeID **mandatory** integer  

### Add-CSPhysItem
Adds a physical item.

Parameters:
- Name **mandatory** string
- ParentID **mandatory** integer
- PhysicalItemSubType **mandatory** integer, the ID number of the physical item type created in the physical items workspace
- HomeLocation  **mandatory** string
- Description string
- UniqueID string
- Keywords string
- LocatorType string
- RefRate string
- OffsiteStorageID string
- ClientName string
- TemporaryID string
- LabelType string
- ClientID integer
- NumberOfCopies integer
- NumberOfLabels integer
- NumberOfItems integer
- GenerateLabel boolean 

### Add-CSPhysContainer
Adds a physical container.

Parameters:
- Name **mandatory** string
- ParentID **mandatory** integer
- PhysicalItemSubType **mandatory** integer, the ID number of the physical item type created in the physical items workspace
- HomeLocation  **mandatory** string
- Description string
- UniqueID string
- Keywords string
- LocatorType string
- RefRate string
- OffsiteStorageID string
- ClientName string
- TemporaryID string
- LabelType string
- ClientID integer
- NumberOfCopies integer
- NumberOfLabels integer
- NumberOfItems integer
- GenerateLabel boolean 

### Add-CSPhysBox
Adds a physical box.

Parameters:
- Name **mandatory** string
- ParentID **mandatory** integer
- PhysicalItemSubType **mandatory** integer, the ID number of the physical item type created in the physical items workspace
- HomeLocation  **mandatory** string
- Description string
- UniqueID string
- Keywords string
- LocatorType string
- RefRate string
- OffsiteStorageID string
- ClientName string
- TemporaryID string
- LabelType string
- ClientID integer
- NumberOfCopies integer
- NumberOfLabels integer
- NumberOfItems integer
- GenerateLabel boolean 

### Set-CSPhysObjToBox
Adds a physical object to a box, use the update parameters to apply the box details to the item.

Parameters:
- ItemID **mandatory** integer  
- BoxID **mandatory** integer  
- UpdateLocation boolean  
- UpdateRSI boolean  
- UpdateStatus boolean  

### ConvertTo-EncryptedPassword
Outputs an encrypted version of a password when you want to store your password in a script

Parameters:
- Password **mandatory** string