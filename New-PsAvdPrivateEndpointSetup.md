# New-PsAvdPrivateEndpointSetup

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **SubnetId** | String[] | The subnet Id(s)  to use for the Private Endpoint | |
| **KeyVault** | Microsoft.Azure.Commands.KeyVault.Models.PSKeyVaultIdentityItem | The Storage Account to use for the Private Endpoint | |
| **StorageAccount** | Microsoft.Azure.Commands.Management.Storage.Models.PSStorageAccount | The KeyVault to use for the Private Endpoint | |

> [!NOTE] The `KeyVault` and `StorageAccount` parameters are mutually exclusive. You can only use one of them at a time.
>
## Description

This function creates a private endpoint for the specified Storage Account or Key Vault which is connected to the specified subnet. The private endpoint allows secure access to the Storage Account or Key Vault over a private link, ensuring that traffic does not traverse the public internet.

## Examples

### Example 1

```powershell
New-PsAvdPrivateEndpointSetup -SubnetId $SubnetId -KeyVault $KeyVault
```

### Example 2

```powershell
New-PsAvdPrivateEndpointSetup -SubnetId $SubnetId -StorageAccount $StorageAccount
```
