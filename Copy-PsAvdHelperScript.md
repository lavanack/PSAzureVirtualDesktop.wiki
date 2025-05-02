# Copy-PsAvdHelperScript

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **ComputerName** | String[] | The destination VM where to copy the logon script(s) | |
| **Source** | String | The source path from which to copy  the logon script(s) | |
| **Destination** | String | The destination path where to copy the logon script(s) | |
| **Credential** | System.Management.Automation.PSCredential | The optional credential for connecting to the AVD session host(s) | |

## Description

This function copies some heper scripts to the given Azure Virtual Desktop hostpool session hosts into the C:\Scripts folder.

## Examples

### Example 1

```powershell
$SessionHosts = Get-AzWvdSessionHost -HostpoolName $HostPoolName -ResourceGroupName $HostPoolResourceGroupName
$SessionHostNames = $SessionHosts.ResourceId -replace ".*/"
Copy-PsAvdHelperScript -ComputerName $SessionHostNames -Destination "C:\Scripts"
```
