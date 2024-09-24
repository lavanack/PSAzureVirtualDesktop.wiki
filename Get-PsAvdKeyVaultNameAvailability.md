# Get-PsAvdKeyVaultNameAvailability

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **VaultName** | String | The vault name. | |

## Description

This function checks that the vault name is valid and is not already in use.

> [!NOTE]
> This function was coded as an alternative to [Test-AzKeyVaultNameAvailability](https://learn.microsoft.com/en-us/powershell/module/az.keyvault/test-azkeyvaultnameavailability) (for testing purpose - not used in this script)

## Examples

### Example 1

```powershell
Get-AzKeyVaultNameAvailability -Name testkv
```
