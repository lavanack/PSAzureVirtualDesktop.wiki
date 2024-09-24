# Remove-PsAvdHostPoolSetup

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPool** | HostPool[] | The HostPool instances (From the `HostPool` PowerShell class). | |
| **FullName** | String[] | The HostPool JSON backup files | |

> [!NOTE]
> The FullName and HostPool parameters are mutually exclusive (different ParameterSets). You can only use one of them.

## Description

Removes the Azure Virtual Desktop HostPools from either the given `HostPool` PowerShell class instances or The HostPool JSON backup files.
All the HostPool related resources are removed (when applicable):

- Azure: HostPool, SessionHosts, AppGroups, Workspace etc.
- AD: Organizational Unit, Computer Accounts, AD Groups, DNS records etc.
- Entra ID resouces (Entra ID Groups, Entra ID Devices etc.)
- Intunes resources (Intune Configuration, Intune Configuration Assignments, Intune Configuration Device Assignments etc)

## Examples

### Example 1

Removes the Azure Virtual Desktop HostPools from either the given `HostPool` PowerShell class instances.

```powershell
Remove-PsAvdHostPoolSetup -HostPool $HostPools
```

### Example 2

Removes the Azure Virtual Desktop HostPools from The HostPool JSON backup files.

```powershell
$LatestHostPoolJSONFile = Get-ChildItem -Path $BackupDir -Filter "HostPool_*.json" -File | Sort-Object -Property Name -Descending
if ($LatestHostPoolJSONFile) {
    Remove-PsAvdHostPoolSetup -FullName $LatestHostPoolJSONFile.FullName
}
```
