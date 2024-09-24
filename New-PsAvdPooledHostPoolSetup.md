# New-PsAvdPooledHostPoolSetup

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPool** | object[] | The HostPool instances (From the `HostPool` PowerShell class). | |
| **ADOrganizationalUnit** | Microsoft.ActiveDirectory.Management.ADOrganizationalUnit | The parent AD Organizational Unit where to add the generated  AD Organizational Units (two intermediate OUs are created : 1 with the region name (eastus2 for instance) and one for the type (PersonalDesktops vs PooledDesktops) where to store HostPool ressources (Session Hosts, Azure File Share AD accounts ....) when the session host vms are AD-joined ()for instance (AVD > easuts2 > PooledDesktops > hp-np-ad-poc-mp-use2-xxx) | |
| **NoMFAEntraIDGroupName** | String | The name of the Entra ID group for which we will exclude the MFA. The group will be created if it doesn't exist. We need a such group for excluding the ServicePrincipal of the storage accounts used for MSIX and FSLogix| |
| **LogDir** | String | The log file directory | "." |
| **AsJob** | Switch | When specified, Azure Virtual Desktop HostPool deployments will be parallelized. Else if will be serialized and it will take more time. | |

## Description

This function *transforms* the `PooledHostPool` PowerShell class instances into Personal Azure Virtual Desktop HostPools. This function is called from
The [New-PsAvdHostPoolSetup](New-PsAvdHostPoolSetup) function.

## Examples

### Example 1

```powershell
New-PsAvdPooledHostPoolSetup -HostPool $PooledHostPools -ADOrganizationalUnit $AVDRootOU -LogDir $LogDir
```
