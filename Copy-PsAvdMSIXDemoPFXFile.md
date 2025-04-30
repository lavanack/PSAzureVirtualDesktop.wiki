# Copy-PsAvdMSIXDemoPFXFile

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **Source** | String | The source enumeration (either 'GitHub' or 'WebSite') | |
| **ComputerName** | String[] | The destination VM where to copy the certificate used to sign the MSIX packages | |
| **Credential** | System.Management.Automation.PSCredential | The optional credential for connecting to the AVD session host(s) | |
| **SecurePassword** | StrSystem.Security.SecureString | The password for proectecting the Private Key of the certificate to import | |

## Description

This function copies the certificate file(s) (*.pfx) from <https://github.com/lavanack/laurentvanacker.com/tree/master/Azure/Azure%20Virtual%20Desktop/MSIX/MSIX> used to sign the MSIX App Attach packages to the given Azure Virtual Desktop hostpool session hosts.

## Examples

### Example 1

```powershell
$SessionHosts = Get-AzWvdSessionHost -HostpoolName $HostPoolName -ResourceGroupName $HostPoolResourceGroupName
$SessionHostNames = $SessionHosts.ResourceId -replace ".*/"
Copy-PsAvdMSIXDemoPFXFile -ComputerName $SessionHostNames
```
