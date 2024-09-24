# New-PsAvdSessionHost

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **HostPoolId** | String | The HostPool ID | |
| **VMName** | String | The name of the VM to add as HostPool session host  | |
| **ResourceGroupName** | String | The resource group name | |
| **KeyVault** | Microsoft.Azure.Commands.KeyVault.Models.PSKeyVault | The Key Vault containing the credentials for the local admin and the AD account for joining the VM to the ActiveDirectory (if needed) | |
| **RegistrationInfoToken** | String | The registration token for adding the session host to the HostPool | |
| **OUPath** | String | The Organizational Unit path where to add the computer account in the ActiveDirectory | |
| **DomainName** | String | The domain name | |
| **VMSize** | String | The VM size | Standard_D2s_v5 |
| **ImagePublisherName** | String | The image publisher name  | microsoftwindowsdesktop |
| **ImageOffer** | String | The image offer | office-365 |
| **ImageSku** | String | The image SKU | win11-23h2-avd-m365 |
| **VMSourceImageId** | String | The image ID in the Azure Compute Gallery (incompatible with the 3 above parameters) |  |
| **DiffDiskPlacement** | String | The DiffDiskPlacement value to use for OS Ephemeral Disk | [DiffDiskPlacement]::None |
| **Tag** | Hashtable | The Tags to add to the Azure VM | |
| **IsMicrosoftEntraIdJoined** | Switch | Indicates if the VM must be Entra ID-joined | |
| **Spot** | Switch | Indicates if the VM will be a Spot instance | |
| **HibernationEnabled** | Switch | Indicates if the VM can be hibernated (incompatible with Spot intance VMS)) | |
| **Intune** | Switch | Indicates if the VM must be Intune managed | |

> [!NOTE]
> The VMSourceImageId and ImagePublisherName/ImageOffer/ImageSku parameters are mutually exclusive (different ParameterSets).

## Description

This function creates a new Azure VM and adds it either to Entra ID or ActiveDirectory and as member of the given HostPool.
This function is called from [Add-PsAvdSessionHost](Add-PsAvdSessionHost) function.

## Examples

### Example 1

Adds a new session host to the HostPool by using the Azure Compute Gallery image.

```powershell
$Params = @{
    HostPoolId               = $HostPoolId 
    VMName                   = $NextSessionHostName
    ResourceGroupName        = $HostPool.ResourceGroupName 
    KeyVault                 = $KeyVault
    RegistrationInfoToken    = $RegistrationInfoToken
    OUPath                   = $OUPath
    DomainName               = $DomainName
    VMSize                   = $VMSize 
    VMSourceImageId          = $VMSourceImageId
    DiffDiskPlacement        = $DiffDiskPlacement
    Tag                      = $Tag
    IsMicrosoftEntraIdJoined = $IsMicrosoftEntraIdJoined
    Spot                     = $Spot
    HibernationEnabled       = $HibernationEnabled
    Intune                   = $Intune
    #Verbose                  = $true
}
New-PsAvdSessionHost @using:Params
```

### Example 2

Adds a new session host to the HostPool by using a marketplace image.

```powershell
$Params = @{
    HostPoolId               = $HostPoolId 
    VMName                   = $NextSessionHostName
    ResourceGroupName        = $HostPool.ResourceGroupName 
    KeyVault                 = $KeyVault
    RegistrationInfoToken    = $RegistrationInfoToken
    OUPath                   = $OUPath
    DomainName               = $DomainName
    VMSize                   = $VMSize 
    DiffDiskPlacement        = $DiffDiskPlacement
    ImagePublisherName       = $ImagePublisherName
    ImageOffer               = $ImageOffer
    ImageSku                 = $ImageSku
    Tag                      = $Tag
    IsMicrosoftEntraIdJoined = $IsMicrosoftEntraIdJoined
    Spot                     = $Spot
    HibernationEnabled       = $HibernationEnabled
    Intune                   = $Intune
    #Verbose                  = $true
}
New-PsAvdSessionHost @using:Params
```
