# Copy-PSLogonScript

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **ComputerName** | String[] | The destination VM where to copy the logon script(s) | |
| **Destination** | String | The destination path where to copy the copy the logon script(s) | |
| **Credential** | System.Management.Automation.PSCredential | The optional credential for connecting to the AVD session host(s) | |
| **SecurePassword** | StrSystem.Security.SecureString | The password for proectecting the Private Key of the certificate to import | |

## Description

This function copies some logon scripts to the given Azure Virtual Desktop hostpool session hosts.

## Examples

### Example 1

```powershell
$SessionHosts = Get-AzWvdSessionHost -HostpoolName $HostPoolName -ResourceGroupName $HostPoolResourceGroupName
$SessionHostNames = $SessionHosts.ResourceId -replace ".*/"
Copy-PSLogonScript -ComputerName $SessionHostNames -Destination "C:\Scripts"
```
