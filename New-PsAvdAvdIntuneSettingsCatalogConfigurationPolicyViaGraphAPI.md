# New-PsAvdAvdIntuneSettingsCatalogConfigurationPolicyViaGraphAPI

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPoolStorageAccountName** | String | The The HostPool storage account name | |
| **HostPoolName** | String | The HostPool name | |
| **StorageEndpointSuffix** | String | The directory where to analyze the log files | core.windows.net |

## Description

This function sets all relevant AVD settings in Intune (under the 'Administrative Templates' levels)

## Examples

### Example 1

```powershell
New-PsAvdAvdIntuneSettingsCatalogConfigurationPolicyViaGraphAPI -HostPoolStorageAccountName $HostPool.GetFSLogixStorageAccountName() -HostPoolName $HostPool.Name
```
