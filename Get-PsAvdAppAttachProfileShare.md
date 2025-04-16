# Get-PsAvdAppAttachProfileShare

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPool** | HostPool[] | The HostPool instances (From the `HostPool` PowerShell class). | |

## Description

This function opens a Windows Explorer instance for each MSIX File Share configured for the given `HostPool` PowerShell class instances.

## Examples

### Example 1

```powershell
Get-PsAvdAppAttachProfileShare -HostPool $HostPools
```
