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

This function serves as the backbone of the script and operates in the following manner:

- The required DNS forwarders are created in the Active Directory DNS (if not already present) for the Azure File Shared and the Azure Key Vaults.
- The `AVD` Organization Unit (OU) is created in the Active Directory domain (if not already present). A GPO is created and linked to this OU if Active Directory is configured as the identity provider. If EntraID is choosen, a dedicated Intune Configuration profile is created (The naming convention `[<HostPool Name>] AVD Policy` is used ). The following settings are configured:
  - Network Settings
  - Session Time Settings
  - Enabing [Screen Capture Protection](https://learn.microsoft.com/en-us/azure/virtual-desktop/screen-capture-protection)
  - Enabling [Watermarking](https://learn.microsoft.com/en-us/azure/virtual-desktop/watermarking)
  - Enabling and using the new [performance counters](https://learn.microsoft.com/en-us/training/modules/install-configure-apps-session-host/10-troubleshoot-application-issues-user-input-delay)
- The `AVD/PersonalDesktops` and `AVD/PooledDesktops` OUs are also created
- The following Starter GPOs `Group Policy Reporting Firewall Ports` and `Group Policy Remote Update Firewall Ports` are also created and linked to the `AVD` OU
- Two starter GPOs (`Group Policy Reporting Firewall Ports` and `Group Policy Reporting Firewall Ports`) are also imported.
- The `Desktop Virtualization Power On Off Contributor` role-based access control (RBAC) role is assigned to the Azure Virtual Desktop service principal with your Azure subscription as the assignable scope. More details [here](https://learn.microsoft.com/en-us/azure/virtual-desktop/start-virtual-machine-connect?tabs=azure-portal#assign-the-desktop-virtualization-power-on-contributor-role-with-the-azure-portal).
- Every HostPool is processed based on its type (more details [here](HostPool-PowerShell-Classes)) by calling either the [New-AzAvdPersonalHostPoolSetup](New-AzAvdPersonalHostPoolSetup) or the [New-AzAvdPooledHostPoolSetup](New-AzAvdPooledHostPoolSetup) functions (sequentially or via a parallel processing if the `-AsJob` switch is specified).
- The same random number is used for the Index for the Personal and Pooled host pool index to minimize the risk of name collisions per Azure region.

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
