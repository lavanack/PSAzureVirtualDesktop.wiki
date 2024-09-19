# Wait-PsAvdRunPowerShell

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **HostPoolName** | String | The HostPool name  |  |
| **ResourceGroupName** | String | The resource group name | |
| **Seconds** | int | The time expressed in seconds between two attempts | 30 |
| **Attempts** | int | The number of attempts | 10 |

## Description

This function waits that every session hosts of the given HostPool be ready to run PowerShell scripts.

## Examples

### Example 1

```powershell
Wait-PsAvdRunPowerShell -HostPoolName $HostPoolName -ResourceGroupName $HostPoolResourceGroupName
```
