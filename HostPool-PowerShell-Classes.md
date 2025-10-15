# HostPool PowerShell Classes

- [HostPool PowerShell Classes](#hostpool-powershell-classes)
  - [Context](#context)
  - [Enumerations](#enumerations)
    - [IdentityProvider](#identityprovider)
    - [HostPoolType](#hostpooltype)
    - [DiffDiskPlacement](#diffdiskplacement)
  - [PowerShell Classes](#powershell-classes)
    - [HostPool PowerShell Class (Base Class)](#hostpool-powershell-class-base-class)
      - [HostPool PowerShell Class \> Properties](#hostpool-powershell-class--properties)
      - [HostPool PowerShell Class \> Constructor](#hostpool-powershell-class--constructor)
      - [HostPool PowerShell Class \> Methods](#hostpool-powershell-class--methods)
    - [PooledHostPool PowerShell Class](#pooledhostpool-powershell-class)
      - [PooledHostPool PowerShell Class \> Properties](#pooledhostpool-powershell-class--properties)
      - [PooledHostPool PowerShell Class \> Constructor](#pooledhostpool-powershell-class--constructor)
      - [PooledHostPool PowerShell Class \> Methods](#pooledhostpool-powershell-class--methods)
      - [PooledHostPool PowerShell Class \> Examples](#pooledhostpool-powershell-class--examples)
    - [PersonalHostPool PowerShell Class](#personalhostpool-powershell-class)
      - [PersonalHostPool PowerShell Class \> Properties](#personalhostpool-powershell-class--properties)
      - [PersonalHostPool PowerShell Class \> Constructor](#personalhostpool-powershell-class--constructor)
      - [PersonalHostPool PowerShell Class \> Methods](#personalhostpool-powershell-class--methods)
      - [PersonalHostPool PowerShell Class \> Examples](#personalhostpool-powershell-class--examples)

## Context

This file describes the underlying PowerShell classes used in the [PSAzureVirtualDesktop](https://www.powershellgallery.com/packages/PSAzureVirtualDesktop/) PowerShell Module.
These classes allows you to define Azure Virtual Desktop Host Pools (Pooled and Personal) with a set of properties and methods to manage them from PowerShell. Once defined, they are deployed in Azure via the [New-PsAvdHostPoolSetup](New-PsAvdHostPoolSetup) function.

## Enumerations

### IdentityProvider

This is an enumeration that defines the types of identity providers that can be used for a  host pool via the Powershell classes defined in this document:

- `ActiveDirectory`: This represents an Active Directory identity provider.
- `MicrosoftEntraID`: This represents a Microsoft EntraID identity provider.

### HostPoolType

This is an enumeration that defines the types of host pools that can be created:

- `Personal`: This represents a personal host pool.
- `Pooled`: This represents a pooled host pool.

### DiffDiskPlacement

This is an enumeration that defines the types of OS Ephemeral Disks if used for the session hosts:

- `ResourceDisk`: This represents Ephemeral OS disk is stored on VM's temp/resource disk
- `CacheDisk`: This represents Ephemeral OS disk is stored on VM's OS cache disk
- `None`: This represents the OS Ephemeral Disk is not used
  
## PowerShell Classes

### HostPool PowerShell Class (Base Class)

This is the Base class for the PooledHostPool and PersonalHostPool PowerShell classes. It contains the common properties and methods for both HostPool types:

#### HostPool PowerShell Class > Properties

- IdentityProvider: the identity provider to use for the host pool (Default Value: `ActiveDirectory` - from the [IdentityProvider](#identityprovider) enum)
- Name : The HostPool Name based on the following  naming convention: hp-<np|pd>-<ad|ei>-<3-letter project code>-<mp|cg>-<3 or 4-letter Azure location>-<3-digit Index>)
  - hp: for HostPool
  - np: Non-Persistent for Pooled HostPool
  - pd: Personal Desktop for Personal HostPool
  - ad: Active Directory for AD Domain joined Session Hosts
  - ei: Microsoft Entra ID for Azure AD/Microsoft Entra joined Session Hosts
  - mp: MarketPlace for image coming from MarketPlace Gallery
  - cg: Compute Gallery for image coming from Compute Gallery
  - 3-letter project code: 'poc' is used here
  - The 3 or 4-letter Azure location is generated automatically based on the Location property. This comes from the [resourcelocations.json](https://github.com/mspnp/AzureNamingTool/blob/main/src/repository/resourcelocations.json) file from the [AzureNamingTool](https://github.com/mspnp/AzureNamingTool) GitHub repository (Def. It ca be changed.

- NamePrefix  : The HostPool Name prefix based on the following  naming convention: <n|p><a|e><1-letter project code><m|c><3 or 4-letter Azure location>-<3-digit Index>
  - n: Non-Persistent for Pooled HostPool
  - p: Personal Desktop for Personal HostPool
  - a: Active Directory for AD Domain joined Session Hosts
  - e: Microsoft Entra ID for Azure AD/Microsoft Entra ID joined Session Hosts
  - 1-letter project code: 'p' is used here ('p' for 'poc')
  - m: MarketPlace for image coming from MarketPlace Gallery
  - c: Compute Gallery for image coming from Compute Gallery)
  - The 3 or 4-letter Azure location is the same the one used for the name
  - The index is the same the one used for the name
- Type will be used to differentiate between Pooled and Personal HostPools (from the [HostPoolType](#hostpooltype) enum). The value is set by the child classes.
- VMNumberOfInstances: Number of VMs in the HostPool (Default Value: `3`)
- SubnetId: Azure Subnet Id for the session hosts (The same subnet by the Domain Controller used in this POC)
- KeyVault: Cedentials KeyVault for the local admin account and the AD Domain Join account for this host pool
- Intune: Boolean to indicate if the session host will be registered as Intune devices (Default Value: `$false`)
- Spot: Boolean to indicate if the VMs are Spot VMs (Default Value: `$false`).
- ScalingPlan: Boolean to indicate if the HostPool is associated with a scaling plan (Default Value: `$false`). The scaling plan is created by the [New-PsAvdScalingPlanSetup](New-PsAvdScalingPlanSetup) function with hard-coded settings..
- VMSize: Azure VM Size (Default Value: `Standard_D2s_v5`)
- ImagePublisherName: Image Publisher Name
- ImageOffer: Image Offer
- ImageSku: Image SKU
- VMSourceImageId: Azure VM Source Image Id from an Azure Compute Gallery
- LoadBalancerType for the HostPool Balancer Type. The value is set by the child classes.
- DiffDiskPlacement for the HostPool OS Ephemeral Disk Placement if any. The default value is `None` (from the [DiffDiskPlacement](#diffdiskplacement) enum)
- AzLocationShortNameHT: This static member is a hashtable that maps Azure Location to a 2 or 3-letter Azure location code. It is used to generate the HostPool Name based on the Azure Location. This hashtable is set (via the hidden static BuildAzureLocationShortNameHashtable method) during the first instanciation of an object of the HostPool class. The Key is the Azure Location name (in one word) and the Value is an object with some properties including the Azure location shortname.
- AzEphemeralOsDiskSkuHT: This static member is a hashtable that maps an Azure location to the Ephemeral OS Disk SKUs allowed in this Azure location. This hashtable is set (via the hidden static BuildAzureEphemeralOsDiskSkuHashtable method) during the first instanciation of an object of the HostPool class. The Key is the Azure Location and the Value is the Azure VM SKUs in this location enabling for a such feature (The VMProfileOsdiskSizeGb is considered for listing the Azure VM SKUs).
- VMProfileOsdiskSizeGb: This static member is the size of the OS disk in GB (Default Value: `127`)
- UseKeyVaultForStorageAccountKey_: This static member is a boolean to indicate if the Storage Account Key is stored in the KeyVault. The default value is `$false`. Is mainly for internal MCAPS Microsoft subscription and to be compliant with the Secure Future Initiative (SFI) applied in September 2024 (when setting the value to `$true`).

> [!NOTE]
> cf. <https://github.com/microsoft/CloudAdoptionFramework/tree/master/ready/AzNamingTool> for more details about Azure Naming Convention

#### HostPool PowerShell Class > Constructor

The following properties are set by default and the following methods are called by the constructor of the class:

- HostPool([Object] $KeyVault)
  - Properties
    - SubnetId: The Id of the subnet used by the Domain Controller. This is programmatically determined by the constructor (The code has to be run from the Domain Controller).
  > [!NOTE]
  We'll use the same subnet for the session hosts in this POC (In a production environment using a dedicated subnet for the session hosts is recommended).
  - **Location: This value is programmatically set by determining the location of the Virtual Network used by the Domain Controller. All resources will be deployed in the same Azure location**
  - VMSIze: `Standard_D2s_v5`
  - VMNumberOfInstances: `3`
  - Spot: `$false` via the DisableSpotInstance() function
  - Intune: `$false` via the DisableIntune() function
  - SSO: `$false` via the DisableSSO() function
  - ScalingPlan: `$false` via the DisableScalingPlan() function
  - KeyVault: Contsructor parameter
  - IdentityProvider: `[IdentityProvider]::ActiveDirectory`

- HostPool([Object] $KeyVault , [string] $SubnetId)
  - Same settings as the previous constructor but with the SubnetId parameter set by the user.

#### HostPool PowerShell Class > Methods

- BuildAzureLocationShortNameHashtable(): This static method builds the AzLocationShortNameHT hashtable that maps Azure Location to a 3 or 4-letter Azure location code. It is used to generate the HostPool Name and NamePrefix based on the Azure Location.
- BuildAzureEphemeralOsDiskSkuHashtable([String] $Location, [uint16]$OSImageSizeInGB): This static method builds the AzEphemeralOsDiskSkuHT hashtable that maps Azure Location to a list of Azure VM SKUs in this location enabling for a such feature (The OSImageSizeInGB is considered for listing the Azure VM SKUs).
- UseKeyVaultForStorageAccountKey(): This static method sets the UseKeyVaultForStorageAccountKey_ property to `$true` to store the Storage Account Key in the KeyVault.
- UseKeyVaultForStorageAccountKey([boolean] $UseKeyVaultForStorageAccountKey): This static method sets the UseKeyVaultForStorageAccountKey_ property to the value of the specified parameter.
- GetAzureEphemeralOsDiskSku(): This static method returns all Azure VM SKUs that support the OS Ephemeral Disk feature. The [HostPool]::VMProfileOsdiskSizeGb value is used to filter the Azure VM SKUs.
- Init([Object] $KeyVault, [string] $SubnetId): This method is called by the constructors for setting HostPool properties.
- GetAzAvdWorkSpaceName(): Gets the related Azure AVD WorkSpace Name. The naming convention is "ws-\<HostPool Name\>".
- GetAzAvdScalingPlanName(): Gets the related Azure AVD Scaling Plan Name. The naming convention is "sp-\<HostPool Name\>".
- GetLogAnalyticsWorkSpaceName(): Gets the related Azure Log Analytics WorkSpace Name. The naming convention is "log-\<HostPool Name\>".
- GetPropertyForJSON(): Returns some properties of the class used to export the object in a JSON structure and stored in a dedicated file if needed.
- GetResourceGroupName(): Gets the related Azure resource group name. The naming convention is "rg-\<HostPool Name\>".
- GetKeyVaultName(): Gets the related Azure key vault name. The naming convention is "kv-\<HostPool Name\>".
- SetVMNumberOfInstances([uint16] $VMNumberOfInstances): Set the number of VMs in the HostPool
- DisableSSO(): Disable Single-Sign One (SSO) for the session hosts
- EnableSSO(): Enable Single-Sign One (SSO) for the session hosts
- DisableIntune(): Disable Intune registration for the session hosts
- EnableIntune(): Enable Intune registration for the session hosts
- DisableScalingPlan(): Disable the Scaling Plan for the HostPool
- EnableScalingPlan(): Enable the Scaling Plan for the HostPool
- DisableWatermarking(): Disable the Watermarking for the HostPool
- EnableWatermarking(): Enable the Watermarking for the HostPool
- DisablePrivateEndpoint(): Disable the PrivateEndpoint for the HostPool
- EnablePrivateEndpoint([string[]] $PrivateEndpointSubnetId): Enable the PrivateEndpoint for the HostPool
- DisableSpotInstance(): Disable Spot VMs for the session hosts
- EnableSpotInstance(): Enable Spot VMs for the session hosts
- DisableEphemeralOSDisk(): Disable the OS Ephemeral Disk for the session hosts
- EnableEphemeralOSDisk([DiffDiskPlacement] $DiffDiskPlacement): Enable the OS Ephemeral Disk for the session hosts. The parameter is the type of OS Ephemeral Disk (ResourceDisk or CacheDisk) from the [DiffDiskPlacement](#diffdiskplacement) enum.
- RefreshNames(): hidden method overwritten by the child classes to refresh the Name and NamePrefix properties based on the properties of the child class.
- IsMicrosoftEntraIdJoined(): Check if the HostPool is Azure AD/Microsoft Entra ID joined (returns a boolean value)
- IsActiveDirectoryJoined(): Check if the HostPool is AD Domain joined (returns a boolean value)
- SetIdentityProvider([IdentityProvider] $IdentityProvider): Set the identity provider for the HostPool (Active Directory or Microsoft Entra ID)
- SetVMSize([string] $VMSize): Sets the Azure VM Size for the HostPool
- SetLocation([string] $Location): Sets the Azure Location for the HostPool
- SetName([string] $Name, [string] $NamePrefix): Sets the HostPool Name and Name Prefix (User customisation)
- SetImage([string] $ImagePublisherName, [string] $ImageOffer, [string] $ImageSku): Sets the Image Publisher Name, Image Offer and Image SKU for the HostPool
- SetVMSourceImageId([string] $VMSourceImageId): Sets the Azure VM Source Image Id from an Azure Compute Gallery

> [!IMPORTANT]
> Except for the static Build*and Is* methods and the constructors, all the methods returns the HostPool object to allow chaining. For instance :
>
> ```PowerShell
> $hostPool = [HostPool]::new($keyVault).SetVMNumberOfInstances(5).EnableIntune()
> ```
>
This is also the case for the child classes.

### PooledHostPool PowerShell Class

#### PooledHostPool PowerShell Class > Properties

This class inherits from the [HostPool](#hostpool-powershell-class-base-class) PowerShell class and adds the following properties:

- MaxSessionLimit: Maximum number of sessions per user (Default Value: `5`)
- FSLogix: Boolean to indicate if FSLogix is enabled (Default Value: `$true`)
- MSIX: Boolean to indicate if MSIX App Attach is enabled (Default Value: `$true`)
- AppAttach: Boolean to indicate if Azure App Attach is enabled (Default Value: `$false`)
- Index: Incremental index of the HostPool (Starting Value: `1`). Every time a PooledHostPool is created without specifiyng an Index (via the SetIndex method - implemented in the child classes), the index is incremented by 1.

> [!NOTE]
> MSIX App Attach and Azure App Attach can be used together (not on the same application. You can have two versions of the same applications with Azure App Attach but they can not be run at the same time. You can't have have two versions of the same applications with MSIX - more details [here](https://learn.microsoft.com/en-us/azure/virtual-desktop/app-attach-overview?pivots=app-attach)) **but not in this POC**. I choose to automatically disable one when you enable the other (MSIX App Attach vs. Azure App Attach).
>
> I also choosed to implement Azure App Attach with only Active Directory Domain Services (AD DS) in this POC (It can also be implemented with Microsoft Entra ID as explained [here](https://learn.microsoft.com/en-us/azure/virtual-desktop/app-attach-overview?pivots=app-attach#identity-providers). MSIX supports only Active Directory Domain Services (AD DS).
>
> Azure App Attach applications can also be shared between HostPools as explained [here](https://learn.microsoft.com/en-us/azure/virtual-desktop/app-attach-overview?pivots=app-attach) but I choose to isolate them per HostPool (so also per Azure Resource Group) so every HostPool configuration is isolated.

#### PooledHostPool PowerShell Class > Constructor

The following properties are set by default and the following methods are called by the constructor of the class:

- PooledHostPool([Object] $KeyVault):base($KeyVault)
  - Properties
    - [PooledHostPool]::Index is Incremented
    - Type: `Pooled`
    - ImagePublisherName: Image Publisher Name (Default Value: `MicrosoftWindowsDesktop`)
    - ImageOffer: Image Offer (Default Value: `office-365`)
    - ImageSku: Image SKU (Default Value: `win11-23h2-avd-m365`)
    - FSLogix: `$true`
    - MSIX: `$true`
    - LoadBalancerType: `BreadthFirst`
  - Methods
    - refreshNames(): To refresh the Name and NamePrefix properties based on the properties of the child class. With the default values the Name and NamePrefix are set as follows:
      - NamePrefix: `"hp-pd-ad-poc-mp-use-<3-digit Index>`
      - NamePrefix: `"papmuse<3-digit Index>`

- PooledHostPool([Object] $KeyVault, [string] $SubnetId):base($KeyVault, $SubnetId)
  - Same settings as the previous constructor but with the SubnetId parameter set by the user.

> [!NOTE]
> The HostPool constructor is called by the child class constructors

#### PooledHostPool PowerShell Class > Methods

- Init(): This method is called by the constructors for setting PooledHostPool properties.
- ResetIndex(): Resets the Index to 0
- GetFSLogixStorageAccountName(): Returns the FSLogix Storage Account Name based on the HostPool Name
- GetMSIXStorageAccountName(): Returns the MSIX Storage Account Name based on the HostPool Name
- SetLoadBalancerType([Microsoft.Azure.PowerShell.Cmdlets.DesktopVirtualization.Support.LoadBalancerType] $LoadBalancerType): Sets the Load Balancer Type for the Pooled HostPool
- SetIndex([uint16] $Index): Sets the Index for the HostPool
- SetMaxSessionLimit([uint16] $MaxSessionLimit): Sets the maximum number user sessions per host pool
- DisableFSLogix(): Disables FSLogix for the HostPool
- EnableFSLogix(): Enables FSLogix for the HostPool
- DisableMSIX(): Disables MSIX App Attach for the HostPool
- EnableMSIX(): Enables MSIX App Attach for the HostPool (and disables Azure App Attach)
- DisableAppAttach(): Disables Azure App Attach for the HostPool
- EnableAppAttach(): Enables Azure App Attach for the HostPool (and disables MSIX)
- SetIdentityProvider([IdentityProvider] $IdentityProvider): Sets the identity provider for the HostPool (Active Directory or Microsoft Entra ID). If the session host are Microsoft Entra ID joined, the MSIX feature is disabled (not compatible as explained [here](https://learn.microsoft.com/en-us/azure/virtual-desktop/app-attach-overview?pivots=msix-app-attach#identity-providers))Overwrites the parent method.
- RefreshNames() : Refresh the Name and NamePrefix properties based on the properties of the child class.

#### PooledHostPool PowerShell Class > Examples

```PowerShell
# Use case 1: Deploy a Pooled HostPool with 3 (default value) Session Hosts (AD Domain joined) with FSLogix
$HostPool = [PooledHostPool]::new($HostPoolSessionCredentialKeyVault)
# Use case 2: Deploy a Pooled HostPool with 3 (default value) Session Hosts (AD Domain joined) with FSLogix, Ephemeral OS Disk (ResourceDisk mode) and a Standard_DS3_v2 size (compatible with Ephemeral OS Disk)
$HostPool = [PooledHostPool]::new($HostPoolSessionCredentialKeyVault).SetVMSize('Standard_D8ds_v5').EnableEphemeralOSDisk([DiffDiskPlacement]::ResourceDisk)
# Use case 3: Deploy a Pooled HostPool with 3 (default value) Session Hosts (Azure AD/Microsoft Entra ID joined) with FSLogix and Spot Instance VMs and setting the LoadBalancer Type to DepthFirst
$HostPool = [PooledHostPool]::new($HostPoolSessionCredentialKeyVault).SetIdentityProvider([IdentityProvider]::MicrosoftEntraID).EnableSpotInstance().SetLoadBalancerType([Microsoft.Azure.PowerShell.Cmdlets.DesktopVirtualization.Support.LoadBalancerType]::DepthFirst)
# Use case 4: Deploy a Pooled HostPool with 3 (default value) Session Hosts (Azure AD/Microsoft Entra ID joined, enrolled with Intune) with FSLogix and a Scaling Plan
$HostPool = [PooledHostPool]::new($HostPoolSessionCredentialKeyVault).EnableIntune().EnableScalingPlan()
```

### PersonalHostPool PowerShell Class

#### PersonalHostPool PowerShell Class > Properties

This class inherits from the HostPool PowerShell class and adds the following properties:

- Index: Incremental index of the HostPool (Starting Value: `1`). Every time a PersonalHostPool is created without specifiyng an Index (via the SetIndex method - implemented in the child classes), the index is incremented by 1.
- HibernationEnabled: Boolean to indicate if the session hosts are hibernated when not in use (Default Value: `$false` - more details [here](https://learn.microsoft.com/en-us/azure/virtual-machines/hibernate-resume)).

> [!NOTE]
>This setting (HibernationEnabled) is incompatible with Stop Intance VMs/Session Hosts.

#### PersonalHostPool PowerShell Class > Constructor

The following properties are set by default and the following methods are called by the constructor of the class:

- PersonalHostPool([Object] $KeyVault):base($KeyVault)
  - Properties
    - [PersonalHostPool]::Index is Incremented
    - Type: `Personal`
    - ImagePublisherName: Image Publisher Name (Default Value: `MicrosoftWindowsDesktop`)
    - ImageOffer: Image Offer (Default Value: `windows-11`)
    - ImageSku: Image SKU (Default Value: `win11-23h2-ent`)
    - HibernationEnabled: `$false`
  - Methods
    - refreshNames(): To refresh the Name and NamePrefix properties based on the properties of the child class. With the default values the Name and NamePrefix are set as follows:
      - NamePrefix: `"hp-np-ad-poc-mp-use-<3-digit Index>`
      - NamePrefix: `"napuse<3-digit Index>`

- PersonalHostPool([Object] $KeyVault, [string] $SubnetId):base($KeyVault, $SubnetId)
  - Same settings as the previous constructor but with the SubnetId parameter set by the user.

#### PersonalHostPool PowerShell Class > Methods

- ResetIndex(): Resets the Index to 0
- SetIndex([uint16] $Index): Sets the Index for the HostPool
- DisableHiberation(): Disables hibernation for the HostPool
- EnableHiberation(): Enables hibernation for the HostPool
- DisableSpotInstance(): Disable Spot VMs for the session hosts
- EnableSpotInstance(): Enable Spot VMs for the session hosts
- RefreshNames() : Refresh the Name and NamePrefix properties based on the properties of the child class.

#### PersonalHostPool PowerShell Class > Examples
  
  ```PowerShell
# Use case 1: Deploy a Personal HostPool with 2 Session Hosts (AD Domain joined and without FSLogix and MSIX - Not necessary for Personal Desktops) 
$HostPool = [PersonalHostPool]::new($HostPoolSessionCredentialKeyVault).SetVMNumberOfInstances(2)
# Use case 2: Deploy a Personal HostPool with 3 (default value) Session Hosts (Azure AD/Microsoft Entra ID joined and without FSLogix and MSIX - Not necessary for Personal Desktops), Hibernation enabled and a Scaling Plan 
$HostPool = [PersonalHostPool]::new($HostPoolSessionCredentialKeyVault).SetIdentityProvider([IdentityProvider]::MicrosoftEntraID).EnableHibernation().EnableScalingPlan()
  ```
  