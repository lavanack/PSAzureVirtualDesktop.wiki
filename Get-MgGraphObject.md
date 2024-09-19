# Get-MgGraphObject

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **Uri** | String | The Graph API URI | |

## Description

The function connects to the Graph API Interface and gets all items from the API that are paginated

>[!NOTE]
> Based on <https://github.com/andrew-s-taylor/public/blob/main/Powershell%20Scripts/Intune/function-getallpagination.ps1>

## Examples

### Example 1

```powershell
Get-MgGraphObject -Uri "https://graph.microsoft.com/beta/deviceManagement/managedDevices"
```

### Example 2

```powershell
Get-MgGraphObject -Uri "https://graph.microsoft.com/beta/deviceManagement/groupPolicyUploadedDefinitionFiles?`$filter=fileName+eq+'fslogix.admx'"

```

### Example 3

```powershell
Get-MgGraphObject -Uri "https://graph.microsoft.com/beta/deviceManagement/configurationCategories?`$filter=technologies+has+'mdm'+and+description+eq+'FSLogix'"
```
