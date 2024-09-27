# Set-FSLogixRegistryItemProperty.ps1

## Parameters

| **HostPoolStorageAccountName** | String | The The HostPool storage account name | |
| **StorageEndpointSuffix** | String | The storage endpoint suffix | core.windows.net |

## Description

This script is used when the Azure VM is Microsoft Entra IS joinded nut not Intune managed.
It sets the FSLogix related registry settings.

## Examples

### Example 1

```powershell
Set-FSLogixRegistryItemProperty.ps1 -HostPoolStorageAccountName $HostPool.GetFSLogixStorageAccountName()
```
