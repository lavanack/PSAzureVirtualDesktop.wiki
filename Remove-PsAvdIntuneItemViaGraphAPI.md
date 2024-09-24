# Remove-PsAvdIntuneItemViaGraphAPI

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPool** | object[] | The HostPool instances (From the `HostPool` PowerShell class). | |

## Description

This function removes all Intune artefacts (Configuration Policies, Management Scripts, Devices) related to the given HostPools.

> [!NOTE]
> This script is an alternative to the [Remove-PsAvdIntuneItemViaCmdlet](Remove-PsAvdIntuneItemViaCmdlet) function but uses the Microsoft Graph API instead of the Microsoft Graph cmdlets.

## Examples

### Example 1

```powershell
$IntuneHostPools = $HostPools | Where-Object -FilterScript { $_.Intune }
Remove-PsAvdIntuneItemViaGraphAPI -HostPool $IntuneHostPools
```
