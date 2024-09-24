# Sync-PsAvdIntuneSessionHostViaGraphAPI

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPool** | object[] | The HostPool instances (From the `HostPool` PowerShell class). | |

## Description

This function synchronizes the session hosts of the given HostPool with Intune using the Microsoft Graph API.

> [!NOTE]
> This script is an alternative to the [Sync-<PsAvdIntuneSessionHostViaCmdlet>](Sync-PsAvdIntuneSessionHostViaCmdlet) function but uses the Microsoft Graph API  instead of the Microsoft Graph cmdlets.

## Examples

### Example 1

```powershell
$IntuneHostPools = $HostPools | Where-Object -FilterScript { $_.Intune }
Sync-PsAvdIntuneSessionHostViaGraphAPI -HostPool $IntuneHostPools
```
