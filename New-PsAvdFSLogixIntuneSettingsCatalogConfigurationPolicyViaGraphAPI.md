# New-PsAvdFSLogixIntuneSettingsCatalogConfigurationPolicyViaGraphAPI

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPoolStorageAccountName** | String | The The HostPool storage account name | |
| **HostPoolName** | String | The HostPool name | |
| **StorageEndpointSuffix** | String | The directory where to analyze the log files | core.windows.net |

## Description

This function sets all relevant FSLogix settings in Intune (under the 'FSLogix', 'Storage' and 'Administrative Templates')

## Examples

### Example 1

```powershell
New-PsAvdFSLogixIntuneSettingsCatalogConfigurationPolicyViaGraphAPI -HostPoolStorageAccountName $HostPool.GetFSLogixStorageAccountName() -HostPoolName $HostPool.Name
```
