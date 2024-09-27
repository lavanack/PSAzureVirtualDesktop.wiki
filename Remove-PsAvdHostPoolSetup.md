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

Can be useful if you have already deployed an Azure Virtual Desktop environment with want to perform a cleanup of the existing environment, you can use this function. It takes either a `$HostPool` array as parameter (so set the parameter values you used for the already deployed environment) or a JSON file. It will remove the previously generated resources (HostPool, Session Hosts, Application Groups, Workspace, etc.) based on the `$HostPool` array or the JSON file. A cleanup is also done in the Active Directory domain (removing the computer accounts of the Session Hosts and the Azure File Shares ...), Microsoft Entra ID, Intune and the Windows Credential Manager.
You can also use this function after the deployment to remove the environment if you are not satisfied with the result or to save costs after testing the deployed resources.
> [!NOTE]
> The JSON files are generated in a dedicated directory as a backup or history file at every run (look for a call to the [GetPropertyForJSON()](HostPool-PowerShell-Classes#hostpool-powershell-class--constructor)) and uses the following naming convention `HostPool_yyyyMMddHHmmss.json`).
>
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
