# Add-PsAvdCategoryFullPath

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **Categories** | object[] | The collection of the categories to process. | |
| **ParentCategory** | object | The parent category. Only used during the recursive call. | |

## Description

This **recursive** function takes deviceManagement configuration categories (Use [Graph Explorer](https://developer.microsoft.com/en-us/graph/graph-explorer) with the GET request on *<https://graph.microsoft.com/beta/deviceManagement/configurationCategories?$filter=technologies+has+'mdm'+and+description+eq+'Administrative+Templates>'* for instance) and add a FullPath property on each category which is set to the path from the top category because by default every category is only aware ot its children. The path delimiter is set to a backslash.
It is called from the following functions for a better processing of the categories (by using the FullPath property):

- [New-PsAvdFSLogixIntuneSettingsCatalogConfigurationPolicyViaGraphAPI](New-PsAvdFSLogixIntuneSettingsCatalogConfigurationPolicyViaGraphAPI)
- [New-PsAvdAvdIntuneSettingsCatalogConfigurationPolicyViaGraphAPI](New-PsAvdAvdIntuneSettingsCatalogConfigurationPolicyViaGraphAPI)

## Examples

### Example 1

Adds a FullPath property on every object of the $AdministrativeTemplatesConfigurationChildCategories to reflect the path from the top categories. For instance \Administrative Templates\Windows Components\Remote Desktop Services\Remote Desktop Session Host\Device and Resource Redirection for the subcategory "Administrative Templates" > "Windows Components" > "Remote Desktop Services" > "Remote Desktop Session Host" > "Device and Resource Redirection" > "Device and Resource Redirection".

```powershell
$AdministrativeTemplatesConfigurationCategory = Get-MgGraphObject -Uri "https://graph.microsoft.com/beta/deviceManagement/configurationCategories?`$filter=technologies+has+'mdm'+and+description+eq+'Administrative+Templates'" -Verbose
[array] $AdministrativeTemplatesConfigurationChildCategories = Get-MgGraphObject -Uri "https://graph.microsoft.com/beta/deviceManagement/configurationCategories?`$filter=rootCategoryId+eq+'$($AdministrativeTemplatesConfigurationCategory.id)'"
Add-PsAvdCategoryFullPath -Categories $AdministrativeTemplatesConfigurationChildCategories
```
