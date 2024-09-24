# Remove-PsAvdIntuneItemViaCmdlet

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPool** | object[] | The HostPool instances (From the `HostPool` PowerShell class). | |

## Description

This function removes all Intune artefacts (Configuration Policies, Management Scripts, Devices) related to the given HostPools.

> [!NOTE]
> This script is an alternative to the [Remove-PsAvdIntuneItemViaGraphAPI](Remove-PsAvdIntuneItemViaGraphAPI) function but uses the Microsoft Graph cmdlets instead of the Microsoft Graph API.

## Examples

### Example 1

```powershell
$IntuneHostPools = $HostPools | Where-Object -FilterScript { $_.Intune }
Remove-PsAvdIntuneItemViaCmdlet -HostPool $IntuneHostPools
```
