# Get-PsAvdNextSessionHostName

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **HostPoolId** | String | The Azure Virtual Desktop HostPool Id | |
| **NamePrefix** | String | The Name Prefix of the future new added session hosts | |
| **VMNumberOfInstances** | int | The number of sessions hosts to add to the given HostPool | |

## Description

This function returns the host names of the next session hosts to be added to the given HostPool.

## Examples

### Example 1

```powershell
Get-PsAvdNextSessionHostName -HostPoolId $HostPoolId -NamePrefix $NamePrefix -VMNumberOfInstances $VMNumberOfInstances
```
