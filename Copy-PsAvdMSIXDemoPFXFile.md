# Copy-PsAvdMSIXDemoPFXFile

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **ComputerName** | String[] | The destination where to copy the certificate used to sign the MSIX packages | |

## Description

This function copies the certificate file(s) (*.pfx) from <https://github.com/lavanack/laurentvanacker.com/tree/master/Azure/Azure%20Virtual%20Desktop/MSIX/MSIX> used to sign the MSIX App Attach packages to the given Azure Virtual Desktop hostpool session hosts.

## Examples

### Example 1

```powershell
$SessionHosts = Get-AzWvdSessionHost -HostpoolName $HostPoolName -ResourceGroupName $HostPoolResourceGroupName
$SessionHostNames = $SessionHosts.ResourceId -replace ".*/"
Copy-PsAvdMSIXDemoPFXFile -ComputerName $SessionHostNames
```
