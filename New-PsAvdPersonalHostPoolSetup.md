# New-PsAvdPersonalHostPoolSetup

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPool** | object[] | The HostPool instances (From the [HostPool](HostPool-PowerShell-Classes) PowerShell class). | |
| **ADOrganizationalUnit** | Microsoft.ActiveDirectory.Management.ADOrganizationalUnit | The parent AD Organizational Unit where to add the generated  AD Organizational Units (two intermediate OUs are created : 1 with the region name (eastus2 for instance) and one for the type (PersonalDesktops vs PooledDesktops) where to store HostPool ressources (Session Hosts, Azure File Share AD accounts ....) when the session host vms are AD-joined ()for instance (AVD > easuts2 > PooledDesktops > hp-np-ad-poc-mp-use2-xxx) | |
| **LogDir** | String | The log file directory | "." |
| **AsJob** | Switch | When specified, Azure Virtual Desktop HostPool deployments will be parallelized. Else if will be serialized and it will take more time. | |

## Description

This function *transforms* the [PersonalHostPool](HostPool-PowerShell-Classes#personalhostpool-powershell-class) PowerShell class instances into Personal Azure Virtual Desktop HostPools. This function is called from
The [New-PsAvdHostPoolSetup](New-PsAvdHostPoolSetup) function.

This function is called by the [New-AzAvdHostPoolSetup](hNew-PsAvdHostPoolSetup)  function for every HostPool of type Personal. It proceeds as follows (not necessary in this order):

- A dedicated OU is created (if not already present) in the Active Directory domain (under the `AVD` OU) per Azure Region. The OU Name is the Azure region name (`EastUS` for instance).
- An other dedicated OU is created in the Active Directory domain (under the `AVD/<Azure Region>/PersonalDesktops` OU) for the every Personal HostPool. The OU name is the HostPool name.
- A Security Global AD Group is created with the naming convention `<HostPoolName> - Desktop Application Group Users` (all test users - via the `AVD Users` AD security Group - are added to the created groups at the end of the script) for the users authorized to use the Desktop Application Group.
- A dedicated Azure Resource Group is created for the HostPool (the naming convention `rg-avd-<HostPoolName>` is used via the `GetResourceGroupName()` function of the [HostPool](HostPool-PowerShell-Classes) PowerShell class as explained [here](HostPool-PowerShell-Classes#hostpool-powershell-class--methods))
- The ADJoin user (The related credentials are stored in the Azure Key Vault) is created if not already present and receives the required rights to add computer accounts to the Active Directory domain (via the [Grant-ADJoinPermission](Grant-PsAvdADJoinPermission) function).
- An Azure Key Vault is also created (with the naming convention `kv-<HostPoolName without dashes and in lowercase>` via the [GetKeyVaultName()](HostPool-PowerShell-Classes#hostpool-powershell-class--methods)) function of the [HostPool](HostPool-PowerShell-Classes) PowerShell class on the dedicated resource group. This KeyVault is secured via a Private Endpoint and the required DNS configuration is also created. This KeyVault is deployed for testing purpose only and is not used for the moment.
- A Pooled Hostpool is also created (with `BreadthFirst` load balancer type)
- A Desktop Application Group is also created (with the naming convention `<HostPoolName>- DAG`) and the `Desktop Virtualization User` RBAC role is assigned to the `<HostPoolName> - Desktop Application Group Users` AD security group.
- A Workspace is also created (with the naming convention `ws-<HostPoolName>` via the [GetAzAvdWorkSpaceName()](HostPool-PowerShell-Classes#hostpool-powershell-class--methods) function of the [HostPool](HostPool-PowerShell-Classes) PowerShell class)
- The Session Hosts are added to the HostPool and are either AD Domain joined or EntraID joined (depending of the identity provider configured). If Entra ID is the used identity provider a dynamic group is created with the following naming convention :  `<HostPoolName> - Devices`
- A Log Analytics Workspace is also deployed (with the naming convention `log-<HostPoolName>`via the [GetLogAnalyticsWorkSpaceName()](HostPool-PowerShell-Classes#hostpool-powershell-class--methods) function of the [HostPool](HostPool-PowerShell-Classes) PowerShell class) and the Session Hosts are connected to it. More details can be found [here](https://learn.microsoft.com/en-us/training/modules/monitor-manage-performance-health/3-log-analytics-workspace-for-azure-monitor) and [here](https://www.rozemuller.com/deploy-azure-monitor-for-windows-virtual-desktop-automated/#update-25-03-2021).
- The [Azure Monitor Agent](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/agents-overview) is also installed on the Session Hosts and the configured event logs and performance counters are collected via a dedicated [Data Collection Rule](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-collection-rule-overview?tabs=portal).

## Examples

### Example 1

```powershell
New-PsAvdPersonalHostPoolSetup -HostPool $PersonalHostPools -ADOrganizationalUnit $AVDRootOU -LogDir $LogDir
```
