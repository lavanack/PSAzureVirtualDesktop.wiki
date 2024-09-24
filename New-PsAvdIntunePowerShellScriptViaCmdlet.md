# New-PsAvdIntunePowerShellScriptViaCmdlet

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPoolName** | String | The HostPool name | |
| **ScriptURI** | String | The URI of the Powershell Script to run | "." |
| **ScriptPath** | string | The local path  of the Powershell Script to run | |

## Description

This function configures Intune to run a PowerShell script (specified by a local path or an URI) on the session hosts of the given HostPool (as a device management script).

> [!NOTE]
> This script is an alternative to the [New-PsAvdIntunePowerShellScriptViaGraphAPI](New-PsAvdIntunePowerShellScriptViaGraphAPI) function but uses the Microsoft Graph cmdlets instead of the Microsoft Graph API.

## Examples

### Example 1

```powershell
New-PsAvdIntunePowerShellScriptViaCmdlet -ScriptURI 'https://raw.githubusercontent.com/lavanack/laurentvanacker.com/master/Azure/Azure%20Virtual%20Desktop/Setup/Enable-NewPerformanceCounter.ps1' -HostPoolName $HostPoolName
```
