# Import-PsAvdWorkbookTemplate

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **Location** | string | The dedicated resource group location | EastUS |
| **HostPool** | HostPool[] | The HostPool instances (From the `HostPool` PowerShell class). | |

## Description

This function adds some useful Azure Virtual Desktop Workbooks :

- AVD - Deep-Insights - ITProCloud: <https://blog.itprocloud.de/assets/files/AzureDeployments/Workbook-AVD-Error-Logging.json>"

## Examples

### Example 1

```powershell
Import-PsAvdWorkbookTemplate -HostPool $HostPool -Location $Location
```
