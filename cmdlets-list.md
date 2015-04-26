**Connections**  
[Open-CSConnections](cmdlets-list#open-csconnections), [Open-CSConnectionSOAP](cmdlets-list#open-csconnectionsoap), [Open-CSConnectionREST](cmdlets-list#open-csconnectionrest), [ConvertTo-EncryptedPassword](cmdlets-list#convertto-encryptedpassword)

**Core Objects**  
[Add-CSFolder](cmdlets-list#add-csfolder), [Add-CSDocument](cmdlets-list#add-csdocument), [Remove-CSNode](cmdlets-list#remove-csnode)  

**Collaboration Objects**  
[Add-CSProjectWorkspace](cmdlets-list#add-csprojectworkspace)

**Users and groups**  
[Add-CSUser](cmdlets-list#add-csuser), [Add-CSGroup](cmdlets-list#add-csgroup), [Remove-CSUser](cmdlets-list#remove-csuser), [Get-CSUserIDByLogin](cmdlets-list#get-csuseridbylogin)  

**Permissions**  
[Get-CSPermissions](cmdlets-list#get-cspermissions), [Set-CSOwner](cmdlets-list#set-csowner), [Set-CSOwnerGroup](cmdlets-list#set-csownergroup), [Set-CSPublicAccess](cmdlets-list#set-cspublicaccess), [Set-CSAssignedAccess](cmdlets-list#set-csassignedaccess), [Remove-CSAssignedAccess](cmdlets-list#remove-csassignedaccess)  

**Classifications**  
[Add-CSClassifications](cmdlets-list#add-csclassifications)  

**Records Management**  
[Add-CSRMClassification](cmdlets-list#add-csrmclassification), [Set-CSFinaliseRecord](cmdlets-list#set-csfinaliserecord)  

**Physical Objects**  
[Add-CSPhysItem](cmdlets-list#add-csphysitem), [Add-CSPhysContainer](cmdlets-list#add-csphyscontainer), [Add-CSPhysBox](cmdlets-list#add-csphysbox), [Set-CSPhysObjToBox](cmdlets-list#set-csphysobjtobox) 

**Template Workspaces**  
[Add-CSBinder](cmdlets-list#add-csbinder), [Add-CSCase](cmdlets-list#add-cscase)

**Renditions**  
[Add-CSRendition](cmdlets-list#add-csrendition)

### Open-CSConnections
Opens connections to both the SOAP and REST APIs. Use this one where possible as you don't need to know which cmdlet uses which API. Uses Content Server authentication. No OTDS or single sign-in support.  

Parameters:
- **Username** *mandatory* string - the login name for the user  
- **Password** *mandatory* string - the users password  
- **ServicesDirectory** *mandatory* string - URL for the SOAP web services e.g. http://server.domain/cws/, http://server.domain/les-services/  
- **Url** *mandatory* string - URL for the REST web services e.g. http://server.domain/otcs/cs.exe/api/v1/ 

### Open-CSConnectionSOAP
Opens a connection to the SOAP API. Will not be able to run cmdlets that rely on the REST API. No OTDS or single sign-in support.  

Cmdlets that use the REST API are noted in the cmdlet documentation. 

Parameters:
- **Username** *mandatory* string - the login name for the user
- **Password** *mandatory* string - the users password
- **ServicesDirectory** *mandatory* string - URL for the SOAP web services e.g. http://server.domain/cws/, http://server.domain/les-services/ 

### Open-CSConnectionREST
Opens a connection to the REST API. Will not be able to run cmdlets that rely on the SOAP API. No OTDS or single sign-in support.  

Cmdlets that use the REST API are noted in the cmdlet documentation. 

Parameters:
- **Username** *mandatory* string - the login name for the user
- **Password** *mandatory* string - the users password
- **ServicesDirectory** *mandatory* string - URL for the SOAP web services e.g. http://server.domain/cws/, http://server.domain/les-services/ 

### Add-CSFolder
Creates a folder.

Parameters:
- **Name** *mandatory* string - the name of the folder
- **ParentID** *mandatory* integer - the folder where the object will be created

### Add-CSDocument
Uploads a document.

Parameters:
- **ParentID** *mandatory* integer - the folder where the object will be created
- **Name** *mandatory* string - the name of the new document
- **Document** *mandatory* string - path to the document to be added

### Add-CSProjectWorkspace
Creates a project workspace. If using an existing workspace, not a template, this will also copy participants and contents of the nominated workspace.

Parameters:
- **Name** *mandatory* string - the name of the project workspace
- **ParentID** *mandatory* integer - the folder where the object will be created
- **TemplateID** *optional* integer - the project template or standard project workspace used to create the new project workspace  

Currently copying from a project template doesn't work. Copying from a project workspace works.

### Add-CSUser
Creates a user

Parameters:
- **Login** *mandatory* string - login for the new user
- **DepartmentGroupID** *mandatory* integer - ID of the department group for the new user, 1001 is DefaultGroup
- **Password** *optional* string - password for the new user
- **FirstName** *optional* string - first name of the new user
- **MiddleName** *optional* string - middle name of the new user
- **LastName** *optional* string - last name of the new user
- **Email** *optional* string - email address of the new user
- **Fax** *optional* string - fax number for the new user (who stil uses faxes?)
- **OfficeLocation** *optional* string - name of the new user's office location
- **Phone** *optional* string - phone number for the new user
- **Title** *optional* string - title for the new user
- **LoginEnabled** *optional* boolean - whether the new user's login is enabled
- **PublicAccessEnabled** *optional* boolean - whether the new user's login has public access enabled
- **CreateUpdateUsers** *optional* boolean - whether the new user's login has public create user access enabled
- **CreateUpdateGroups** *optional* boolean - whether the new user's login has create group access enabled
- **CanAdministerUsers** *optional* boolean - whether the new user's login has administer users access enabled
- **CanAdministerSystem** *optional* boolean - whether the new user's login has system administration access enabled
 
### Add-CSGroup
Creates a group

Parameters:
- **Name** *mandatory* string - name for the new group
- **LeaderID** *optional* integer - user ID for the group leader

### Remove-CSUser
Deletes a user. Can't find a disable function in the API. Can also be used to delete groups.

Parameters:
- **UserID** *mandatory* integer - the ID of the user

### Get-CSUserIDByLogin
Returns the user ID for the specified login

Parameters:
- **Login** *mandatory* string - the user's login name

### Remove-CSNode
Deletes most Content Server objects

Parameters:
- **NodeID** *mandatory* integer - the ID of the object to delete

### Add-CSClassifications
Adds the specified list of classification IDs to the specified item.

Parameters:
- **NodeID** *mandatory* integer - the ID of the object having the classifications added
- **ClassificationIDs** *mandatory* array of integers - The classifications to be added. Use PowerShell array format e.g. -ClassificationIDs @(123456,234567,345678)

### Add-CSRMClassification
Adds an RM classification to the specified item.

Parameters:
- **NodeID** *mandatory* integer - the ID of the object having the RM classification added
- **RMClassificationID** *mandatory* integer - the ID of the RM classification to be added
- **Recurse** switch - whether this change is also applied to all children objects of the item updated

### Set-CSFinaliseRecord
Finalises a classified item.

Parameters:
- **NodeID** *mandatory* integer - the ID of the item to be finalised

### Add-CSPhysItem
Adds a physical item.

Parameters:
- **Name** *mandatory* string - the name of the new item
- **ParentID** *mandatory* integer - the ID of the folder where the object will be created
- **PhysicalItemSubType** *mandatory* integer - the ID number of the physical item type created in the physical items workspace
- **HomeLocation** *mandatory* string - the home location of the new object
- **Description** *optional* string - the description of the new object
- **UniqueID** *optional* string - the UniqueID of the new object - this may be set via the object type definition, so check whether you really want to set this
- **Keywords** *optional* string - any keywords for the new object
- **LocatorType** *optional* string - the locator type of the new object
- **RefRate** *optional* string - the reference rate of the new object
- **OffsiteStorageID** *optional* string - the offsite storage ID of the new object
- **ClientName** *optional* string - the client name of the new object
- **TemporaryID** *optional* string - the temporary ID of the new object
- **LabelType** *optional* string - the label type of the new object to be generated
- **ClientID** *optional* integer - the client ID of the new object
- **NumberOfCopies** *optional* integer - the number of copies of the new object to be generated, check if this is supported on the type you're creating
- **NumberOfLabels** *optional* integer - the number of labels of the new object to be created
- **NumberOfItems** *optional* integer - the number of items based on the new object to be generated
- **GenerateLabel** *optional* boolean  - whether a label should be generated for the new object (works with LabelType and NumberOfLabels)

### Add-CSPhysContainer
Adds a physical container.

Parameters:
- **Name** *mandatory* string - the name of the new item
- **ParentID** *mandatory* integer - the ID of the folder where the object will be created
- **PhysicalItemSubType** *mandatory* integer - the ID number of the physical item type created in the physical items workspace
- **HomeLocation** *mandatory* string - the home location of the new object
- **Description** *optional* string - the description of the new object
- **UniqueID** *optional* string - the UniqueID of the new object - this may be set via the object type definition, so check whether you really want to set this
- **Keywords** *optional* string - any keywords for the new object
- **LocatorType** *optional* string - the locator type of the new object
- **RefRate** *optional* string - the reference rate of the new object
- **OffsiteStorageID** *optional* string - the offsite storage ID of the new object
- **ClientName** *optional* string - the client name of the new object
- **TemporaryID** *optional* string - the temporary ID of the new object
- **LabelType** *optional* string - the label type of the new object to be generated
- **ClientID** *optional* integer - the client ID of the new object
- **NumberOfCopies** *optional* integer - the number of copies of the new object to be generated, check if this is supported on the type you're creating
- **NumberOfLabels** *optional* integer - the number of labels of the new object to be created
- **NumberOfItems** *optional* integer - the number of items based on the new object to be generated
- **GenerateLabel** *optional* boolean  - whether a label should be generated for the new object (works with LabelType and NumberOfLabels)

### Add-CSPhysBox
Adds a physical box.

Parameters:
- **Name** *mandatory* string - the name of the new item
- **ParentID** *mandatory* integer - the ID of the folder where the object will be created
- **PhysicalItemSubType** *mandatory* integer - the ID number of the physical item type created in the physical items workspace
- **HomeLocation** *mandatory* string - the home location of the new object
- **Description** *optional* string - the description of the new object
- **UniqueID** *optional* string - the UniqueID of the new object - this may be set via the object type definition, so check whether you really want to set this
- **Keywords** *optional* string - any keywords for the new object
- **LocatorType** *optional* string - the locator type of the new object
- **RefRate** *optional* string - the reference rate of the new object
- **OffsiteStorageID** *optional* string - the offsite storage ID of the new object
- **ClientName** *optional* string - the client name of the new object
- **TemporaryID** *optional* string - the temporary ID of the new object
- **LabelType** *optional* string - the label type of the new object to be generated
- **ClientID** *optional* integer - the client ID of the new object
- **NumberOfCopies** *optional* integer - the number of copies of the new object to be generated, check if this is supported on the type you're creating
- **NumberOfLabels** *optional* integer - the number of labels of the new object to be created
- **NumberOfItems** *optional* integer - the number of items based on the new object to be generated
- **GenerateLabel** *optional* boolean  - whether a label should be generated for the new object (works with LabelType and NumberOfLabels)

### Set-CSPhysObjToBox
Adds a physical object to a box, use the update parameters to apply the box details to the item.

Parameters:
- **ItemID** *mandatory* integer - the ID of the item to be added to the box 
- **BoxID** *mandatory* integer - the ID of the box where the item is being added
- **UpdateLocation** *optional* boolean - whether the location of the item being added is updated to that of the box
- **UpdateRSI** *optional* boolean - whether the RSI of the item being added is updated to that of the box
- **UpdateStatus** *optional* boolean - whether the status of the item being added is updated to that of the box

### Get-CSPermissions
Returns a CSV list of permissions for the role or user/group. If the role, user or group has no permissions it will return 'No permissions'. If the user or group is not assigned it will return 'Not assigned'.

Parameters:
- **NodeID** *mandatory* - the item to check for permissions
- **Role** *mandatory* - the permissions role to be returned, one of Owner, OwnerGroup, PublicAccess or ACL
- **UserID** *optional* - the id of the user or group to check in the ACL permissions

### Set-CSOwner
Sets the user and/or permissions for the node owner.  

Parameters:
- **NodeID** *mandatory* - the item to have a new owner
- **UserID** *optional* - the id of the owner
- **Permissions** *optional* string - array of permissions to be set
- **Recurse** *optional* switch - whether this change is also applied to the children of the object

Permissions should be an array of strings from the following

* See  
* SeeContents  
* Modify  
* EditAttributes  
* AddItems  
* Reserve  
* DeleteVersions  
* Delete  
* EditPermissions  

### Set-CSOwnerGroup
Sets the group and/or permissions for the node owner group.

Parameters:
- **NodeID** *mandatory* - the item to have a new owner group
- **GroupID** *optional* - the id of the group
- **Permissions** *optional* string - array of permissions to be set
- **Recurse** *optional* switch - whether this change is also applied to the children of the object

### Set-CSPublicAccess
Sets the permissions for the public access role.

Parameters:
- **NodeID** *mandatory* - the item to have a new owner group
- **Permissions** *optional* string - array of permissions to be set
- **Recurse** *optional* switch - whether this change is also applied to the children of the object

### Set-CSAssignedAccess
Sets a user or group and/or their permissions for assigned access on a node.

Parameters:
- **NodeID** *mandatory* - the item to have a new owner group
- **UserID** *optional* - the id of the user or group
- **Permissions** *optional* string - array of permissions to be set
- **Recurse** *optional* switch - whether this change is also applied to the children of the object

### Remove-CSAssignedAccess
Removes a user or group from the assigned access on a node.

Parameters:
- **NodeID** *mandatory* - the item to have a new owner group
- **UserID** *optional* - the id of the user or group
- **Recurse** *optional* switch - whether this change is also applied to the children of the object

### Add-CSBinder
Creates a template workspaces binder object.

**Uses the REST API**

Parameters:
- **TemplateID** *mandatory* integer - the ID of the binder template 
- **ParentID** *mandatory* integer - the ID of the container where the binder will be created
- **ClassificationID** *mandatory* integer - the ID of the classification object on the binder template  
- **Name** *mandatory* string - the name of the binder to be created

### Add-CSCase
Creates a template workspaces case object.

**Uses the REST API**

Parameters:
- **TemplateID** *mandatory* integer - the ID of the case template 
- **ParentID** *mandatory* integer - the ID of the container where the case will be created
- **ClassificationID** *mandatory* integer - the ID of the classification object on the casetemplate  
- **Name** *mandatory* string - the name of the case to be created

### Add-CSRendition
Uploads a document as a rendition of a version.

Parameters:
- **NodeID** *mandatory* integer - the ID of the node where the rendition is added
- **Version** *mandatory* integer - the version number where the rendition is added
- **Type** *mandatory* string - the rendition type name
- **Document** *mandatory* string - path to the document to be added as a rendition

### ConvertTo-EncryptedPassword
Outputs an encrypted version of a password when you want to store your password in a script

Parameters:
- **Password** *mandatory* string - the password to be encrypted