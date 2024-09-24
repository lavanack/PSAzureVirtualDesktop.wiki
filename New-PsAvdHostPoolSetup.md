# New-PsAvdHostPoolSetup

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPool** | HostPool[] | The HostPool instances (From the `HostPool` PowerShell class). | |
| **NoMFAEntraIDGroupName** | String | The name of the Entra ID group for which we will exclude the MFA. The group will be created if it doesn't exist. We need a such group for excluding the ServicePrincipal of the storage accounts used for MSIX and FSLogix| |
| **LogDir** | String | The log file directory | "." |
| **AsJob** | Switch | When specified, Azure Virtual Desktop HostPool deployments will be parallelized. Else if will be serialized and it will take more time. | |

## Description

This function *transforms* the `HostPool` PowerShell class instances into Azure Virtual Desktop HostPools. Depending of the type of the HostPool (Pooled or Personal), 2 helper functions are called ([New-PsAvdPooledHostPoolSetup](New-PsAvdPooledHostPoolSetup) or [New-PsAvdPersonalHostPoolSetup](New-PsAvdPersonalHostPoolSetup)).

## Examples

### Example 1

Create the HostPools for the given `HostPool` PowerShell class instances and exclude the MFA for the users in the "No-MFA Users" group (The ServicePrincipal of the storage accounts created for MSIX and FSLogix will be added to this group). The logs will be saved in the C:\Logs folder. The deployment will be parallelized.

```powershell
New-PsAvdHostPoolSetup -HostPool $HostPools -NoMFAEntraIDGroupName "No-MFA Users" -LogDir "C:\Logs" -AsJob
```

### Example 2

Create the HostPools for the given `HostPool` PowerShell class instances. The default values for for NoMFAEntraIDGroupName and LogDir will be used. The deployment will be serialized.

```powershell
New-PsAvdHostPoolSetup -HostPool $HostPools
```
