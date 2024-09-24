# New-PsAvdIntuneSettingsCatalogConfigurationPolicySettingsViaGraphAPI

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **Setting** | object | The setting to set | |
| **Settings** | object[] | The URI of the Powershell Script to run | "." |
| **SettingValue** | object | The setting value to set (if required) | |
| **Enable** | switch | Specifies if the settings has to be enabled | |
| **Disable** | switch | Specifies if the settings has to be disabled | |

> [!NOTE]
> The Disable and Disable parameters are mutually exclusive (different ParameterSets).

## Description

This function configures an Intune Device Configuration Profile to set a specific setting to a specific value (if required) and enables or disables the setting.

## Examples

### Example 1

Enables the FSLogix Profile Containers configuration setting.

```powershell
#region Getting FSLogix Category and Child Categories
$FSLogixConfigurationCategory = Get-MgGraphObject -Uri "https://graph.microsoft.com/beta/deviceManagement/configurationCategories?`$filter=technologies+has+'mdm'+and+description+eq+'FSLogix'" -Verbose
[array] $FSLogixConfigurationChildCategories = Get-MgGraphObject -Uri "https://graph.microsoft.com/beta/deviceManagement/configurationCategories?`$filter=rootCategoryId+eq+'$($FSLogixConfigurationCategory.id)'"
Add-PsAvdCategoryFullPath -Categories $FSLogixConfigurationChildCategories
#endregion
$FSLogixProfileContainersConfigurationChildCategory = $FSLogixConfigurationChildCategories | Where-Object -FilterScript { $_.FullPath -eq "\FSLogix\Profile Containers" }
$FSLogixProfileContainersConfigurationSettings = Get-MgGraphObject -Uri "https://graph.microsoft.com/beta/deviceManagement/configurationSettings?&`$filter=categoryId%20eq%20%27$($FSLogixProfileContainersConfigurationChildCategory.id)%27%20and%20visibility%20has%20%27settingsCatalog%27%20and%20(applicability/platform%20has%20%27windows10%27)%20and%20(applicability/technologies%20has%20%27mdm%27)"
$CurrentFSLogixProfileContainersConfigurationSetting = $FSLogixProfileContainersConfigurationSettings | Where-Object -FilterScript { $_.FullPath -eq '\FSLogix\Profile Containers\Enabled' }
New-PsAvdIntuneSettingsCatalogConfigurationPolicySettingsViaGraphAPI -Setting $CurrentFSLogixProfileContainersConfigurationSetting -Enable
```

### Example 2

Enables the FSLogix Profile Containers configuration setting.

```powershell
#region Getting FSLogix Category and Child Categories
$FSLogixConfigurationCategory = Get-MgGraphObject -Uri "https://graph.microsoft.com/beta/deviceManagement/configurationCategories?`$filter=technologies+has+'mdm'+and+description+eq+'FSLogix'" -Verbose
[array] $FSLogixConfigurationChildCategories = Get-MgGraphObject -Uri "https://graph.microsoft.com/beta/deviceManagement/configurationCategories?`$filter=rootCategoryId+eq+'$($FSLogixConfigurationCategory.id)'"
Add-PsAvdCategoryFullPath -Categories $FSLogixConfigurationChildCategories
#endregion
$FSLogixProfileContainersConfigurationChildCategory = $FSLogixConfigurationChildCategories | Where-Object -FilterScript { $_.FullPath -eq "\FSLogix\Profile Containers" }
$FSLogixProfileContainersConfigurationSettings = Get-MgGraphObject -Uri "https://graph.microsoft.com/beta/deviceManagement/configurationSettings?&`$filter=categoryId%20eq%20%27$($FSLogixProfileContainersConfigurationChildCategory.id)%27%20and%20visibility%20has%20%27settingsCatalog%27%20and%20(applicability/platform%20has%20%27windows10%27)%20and%20(applicability/technologies%20has%20%27mdm%27)"
$CurrentFSLogixProfileContainersConfigurationSetting = $FSLogixProfileContainersConfigurationSettings | Where-Object -FilterScript { $_.FullPath -eq '\FSLogix\Profile Containers\Locked Retry Count' }
New-PsAvdIntuneSettingsCatalogConfigurationPolicySettingsViaGraphAPI -Settings $FSLogixProfileContainersConfigurationSettings -Setting $CurrentFSLogixProfileContainersConfigurationSetting -SettingValue 3 -Enable
```
