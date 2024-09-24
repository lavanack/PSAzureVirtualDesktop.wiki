# Sync-PsAvdIntuneSessionHostViaCmdlet

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPool** | object[] | The HostPool instances (From the `HostPool` PowerShell class). | |

## Description

This function synchronizes the session hosts of the given HostPool with Intune using the Microsoft Graph cmdlets.

> [!NOTE]
> This script is an alternative to the [Sync-PsAvdIntuneSessionHostViaGraphAPI](Sync-PsAvdIntuneSessionHostViaGraphAPI) function but uses the Microsoft Graph cmdlets instead of the Microsoft Graph API.

## Examples

### Example 1

```powershell
$IntuneHostPools = $HostPools | Where-Object -FilterScript { $_.Intune }
Sync-PsAvdIntuneSessionHostViaCmdlet -HostPool $IntuneHostPools
```
