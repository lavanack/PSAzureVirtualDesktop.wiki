# Add-PsAvdSessionHost

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **HostPoolId** | String | The HostPool ID | |
| **NamePrefix** | String | The name prefix of the VMs to add as HostPool session hosts  | |
| **VMNumberOfInstances** | int | The number of VM instances to add as HostPool session hosts  | |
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
| **LogDir** | String | The log directory | . |
| **Tag** | Hashtable | The Tags to add to the Azure VM | |
| **IsMicrosoftEntraIdJoined** | Switch | Indicates if the VM must be Entra ID-joined | |
| **Spot** | Switch | Indicates if the VM will be a Spot instance | |
| **HibernationEnabled** | Switch | Indicates if the VM can be hibernated (incompatible with Spot intance VMS)) | |
| **Intune** | Switch | Indicates if the VM must be Intune managed | |

> [!NOTE]
> The VMSourceImageId and ImagePublisherName/ImageOffer/ImageSku parameters are mutually exclusive (different ParameterSets).

## Description

This function adds new Azure VM (either Entra ID or ActiveDirectory joined) as member of the given HostPool.
This function calls the [New-PsAvdSessionHost](New-PsAvdSessionHost) function.

## Examples

### Example 1

Adds a new session host to the HostPool by using the Azure Compute Gallery image.

```powershell
Add-PsAvdSessionHost -HostPoolId $CurrentAzWvdHostPool.Id -NamePrefix $CurrentHostPool.NamePrefix -VMNumberOfInstances $CurrentHostPool.VMNumberOfInstances -KeyVault $CurrentHostPool.KeyVault -RegistrationInfoToken $RegistrationInfoToken.Token -DomainName $DomainName -OUPath $CurrentHostPoolOU.DistinguishedName -VMSize $CurrentHostPool.VMSize -VMSourceImageId $CurrentHostPool.VMSourceImageId -DiffDiskPlacement $CurrentHostPool.DiffDiskPlacement -Tag $Tag -IsMicrosoftEntraIdJoined:$CurrentHostPool.IsMicrosoftEntraIdJoined() -Spot:$CurrentHostPool.Spot -HibernationEnabled:$CurrentHostPool.HibernationEnabled -Intune:$CurrentHostPool.Intune -LogDir $LogDir -AsJob #:$AsJob

```

### Example 2

Adds a new session host to the HostPool by using a marketplace image.

```powershell
Add-PsAvdSessionHost -HostPoolId $CurrentAzWvdHostPool.Id -NamePrefix $CurrentHostPool.NamePrefix -VMNumberOfInstances $CurrentHostPool.VMNumberOfInstances -KeyVault $CurrentHostPool.KeyVault -RegistrationInfoToken $RegistrationInfoToken.Token -DomainName $DomainName -OUPath $CurrentHostPoolOU.DistinguishedName -VMSize $CurrentHostPool.VMSize -DiffDiskPlacement $CurrentHostPool.DiffDiskPlacement -ImagePublisherName $CurrentHostPool.ImagePublisherName -ImageOffer $CurrentHostPool.ImageOffer -ImageSku $CurrentHostPool.ImageSku -Tag $Tag -IsMicrosoftEntraIdJoined:$CurrentHostPool.IsMicrosoftEntraIdJoined() -Spot:$CurrentHostPool.Spot -HibernationEnabled:$CurrentHostPool.HibernationEnabled -Intune:$CurrentHostPool.Intune -LogDir $LogDir -AsJob #:$AsJob

```
