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

This function *transforms* the [PooledHostPool](HostPool-PowerShell-Classes#pooledhostpool-powershell-class) PowerShell class instances into Personal Azure Virtual Desktop HostPools. This function is called from
The [New-PsAvdHostPoolSetup](New-PsAvdHostPoolSetup) function.

This function is called by the [New-AzAvdHostPoolSetup](New-PsAvdHostPoolSetup)  function for every HostPool of type Pooled. It proceeds as follows (not necessary in this order):

- A dedicated OU is created (if not already present) in the Active Directory domain (under the `AVD` OU) per Azure Region. The OU Name is the Azure region name (`EastUS` for instance).
- An other dedicated OU is created in the Active Directory domain (under the `AVD/<Azure Region>/PooledDesktops` OU) for the every Pooled HostPool. The OU name is the HostPool name.
- A Security Global AD Group is created with the naming convention `<HostPoolName> - Desktop Application Group Users` (all test users - via the `AVD Users` AD security Group - are added to the created groups at the end of the script) for the users authorized to use the Desktop Application Group.
- A Security Global AD Group is created with the naming convention `<HostPoolName> - Remote  Application Group Users` (all test users - via the `AVD Users` AD security Group - are added to the created groups at the end of the script) for the users authorized to use the Remote Application Group.
- A dedicated Azure Resource Group is created for the HostPool (the naming convention `rg-avd-<HostPoolName>` is used via the [GetResourceGroupName()](HostPool-PowerShell-Classes#hostpool-powershell-class--methods) function of the `HostPool` Powershell Class as explained [here](HostPool-PowerShell-Classes))
- The ADJoin user (The related credentials are stored in the Azure Key Vault) is created if not already present and receives the required rights to add computer accounts to the Active Directory domain (via the `Grant-ADJoinPermission` function).
- If FSLogix is required:
  - A FSLogix file share (called `profiles`) is created in a dedicated Storage Account (the naming convention `fsl<HostPoolName without dashes and in lowercase>` is used via the [GetFSLogixStorageAccountName()](HostPool-PowerShell-Classes#hostpool-powershell-class--methods) function of the [PooledHostPool](HostPool-PowerShell-Classes#pooledhostpool-powershell-class) PowerShell class) on the dedicated resource group, the [required NTFS permissions](https://learn.microsoft.com/en-us/fslogix/how-to-configure-storage-permissions#recommended-acls) are set. Depending of Identity Provider configured (AD vs. EntraID with or without Intune) some additional configuration settings are also enabled (via respectively GPO Settings, Registry Keys or Intune configuration profiles and platform scripts). The credentials for the storage account are stored in Windows Credential Manager. A [redirections.xml](https://learn.microsoft.com/fr-fr/fslogix/tutorial-redirections-xml) file is also created in the file share. If Entra ID is used as identity provider, the MFA is disabled for the Storage Account (via the [New-PsAvdNoMFAUserEntraIDGroup](New-PsAvdNoMFAUserEntraIDGroup) and [New-PsAvdMFAForAllUsersConditionalAccessPolicy](New-PsAvdMFAForAllUsersConditionalAccessPolicy) functions and a dedicated `[AVD] Require multifactor authentication for all users` (defaut value) Conditional Access Policy and a `No-MFA Users` (default value) Entra ID group for the excluded users)
  
> [!NOTE]
> An `odfc` fileshare is also created for the Office Container but it is not used for the moment.
  
- A Private Endpoint is created for the Storage Account and the required DNS configuration is also created.
- If Active Directory is set as identity provider:
  - 3 dedicated AD security groups are created and the required role assignments are done
    - `<HostPoolName> - FSLogix Contributor` (`Storage File Data SMB Share Contributor` role assignment on the Azure File Share): This AD group will contain the end-users that will have a FSLogix Profile Container (all test users - via the `AVD Users` AD security Group).
    - `<HostPoolName> - FSLogix Elevated Contributor` (`Storage File Data SMB Share Elevated Contributor` role assignment on the Azure File Share)
    - `<HostPoolName> - FSLogix Reader` (`Storage File Data SMB Share Reader` role assignment on the Azure File Share)
  - A GPO is also created (name: `<HostPoolName> - FSLogix Settings`) with some settings for:
    - [Profile Container](https://learn.microsoft.com/en-us/fslogix/tutorial-configure-profile-containers#profile-container-configuration)
    - [Timezone redirection](https://learn.microsoft.com/en-us/azure/virtual-desktop/set-up-customize-master-image#set-up-time-zone-redirection)
    - [Disabling automatic updates](https://learn.microsoft.com/en-us/azure/virtual-desktop/set-up-customize-master-image#disable-automatic-updates)
    - [Disabling Storage Sense](https://learn.microsoft.com/en-us/azure/virtual-desktop/set-up-customize-master-image#disable-storage-sense)
    - [Setting antivirus exclusions](https://learn.microsoft.com/en-us/fslogix/overview-prerequisites#configure-antivirus-file-and-folder-exclusions)
    - A FSLogix Profile Container exclusion is set for the `Domain Admins` AD group
- If Entra ID is set as identity provider, the above settings are managed via a dedicated Intune configuration profile (The naming convention `[<HostPool Name>] AVD Policy` is used)
- If MSIX is required (only supported with Active Directory as Identity Provider):
  - A MSIX file share (called `msix`) is created in a dedicated Storage Account (the naming convention `msix<HostPoolName without dashes and in lowercase>`) on the dedicated resource group, the [required NTFS permissions](https://learn.microsoft.com/en-us/azure/virtual-desktop/app-attach-overview?pivots=msix-app-attach#permissions) are set and the account is registered in the Active Directory Domain. The credentials for the storage account are stored in Windows Credential Manager.
  - A Private Endpoint is created for the Storage Account and the required DNS configuration is also created.
  - 3 dedicated AD security groups are created and the required role assignments are done
    - `<HostPoolName> - MSIX Hosts` (`Storage File Data SMB Share Contributor` role assignment on the Azure File Share). This AD group will contain the Session Hosts that will have a MSIX App Attach.
    - `<HostPoolName> - MSIX Share Admins` (`Storage File Data SMB Share Elevated Contributor` role assignment on the Azure File Share)
    - `<HostPoolName> - MSIX Users` (`Storage File Data SMB Share Contributor` role assignment on the Azure File Share). This AD group will contain the end users that will have use MSIX App Attach (all test users - via the `AVD Users` AD security Group).
  - A GPO is also created (name: `<HostPoolName> - MSIX Settings`) with some settings for:
    - [Turning off automatic updates for MSIX app attach applications](https://learn.microsoft.com/en-us/azure/virtual-desktop/app-attach-azure-portal#turn-off-automatic-updates-for-msix-app-attach-applications)
    - [Setting antivirus exclusions](https://learn.microsoft.com/en-us/fslogix/overview-prerequisites#configure-antivirus-file-and-folder-exclusions)
  - Some demo applications (and related certificate) are also deployed  from [here](https://github.com/lavanack/laurentvanacker.com/tree/master/Azure/Azure%20Virtual%20Desktop/MSIX/MSIX)
- An Azure Key Vault is also created (with the naming convention `kv-<HostPoolName without dashes and in lowercase>` via the [GetKeyVaultName()](HostPool-PowerShell-Classes#hostpool-powershell-class--methods) function of the [HostPool](HostPool-PowerShell-Classes) PowerShell class) on the dedicated resource group. This KeyVault is secured via a Private Endpoint and the required DNS configuration is also created. This KeyVault is deployed for testing purpose only and is not used for the moment.
- A Pooled Hostpool is also created.
- A Desktop Application Group is also created (with the naming convention `<HostPoolName>- DAG`) and the `Desktop Virtualization User` RBAC role is assigned to the `<HostPoolName> - Desktop Application Group Users` AD security group.
- A Remote Application Group is also created (with the naming convention `<HostPoolName>- RAG`) and the `Desktop Virtualization User` RBAC role is assigned to the `<HostPoolName> - Desktop Application Group Users` AD security group. Two random applications from the Start Menu are added to this Aplication Group.
- A Workspace is also created (with the naming convention `ws-<HostPoolName>` via the [GetAzAvdWorkSpaceName()](HostPool-PowerShell-Classes#hostpool-powershell-class--methods) function of the [HostPool](HostPool-PowerShell-Classes) PowerShell class)
- The Session Hosts are added to the HostPool and are either AD Domain joined or EntraID joined (depending of the identity provider configured). If Entra ID is the used identity provider a dynamic group is created with the following naming convention :  `<HostPoolName> - Devices`
- A Log Analytics Workspace is also deployed (with the naming convention `log-<HostPoolName>`via the [GetLogAnalyticsWorkSpaceName()](HostPool-PowerShell-Classes#hostpool-powershell-class--methods) function of the [HostPool](HostPool-PowerShell-Classes) PowerShell class) and the Session Hosts are connected to it. More details can be found [here](https://learn.microsoft.com/en-us/training/modules/monitor-manage-performance-health/3-log-analytics-workspace-for-azure-monitor) and [here](https://www.rozemuller.com/deploy-azure-monitor-for-windows-virtual-desktop-automated/#update-25-03-2021).
- The [Azure Monitor Agent](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/agents-overview) is also installed on the Session Hosts and the configured event logs and performance counters are collected via a dedicated [Data Collection Rule](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-collection-rule-overview?tabs=portal).

## Examples

### Example 1

```powershell
New-PsAvdPooledHostPoolSetup -HostPool $PooledHostPools -ADOrganizationalUnit $AVDRootOU -LogDir $LogDir
```
