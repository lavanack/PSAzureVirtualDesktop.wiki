# Get-AdjoinCredential

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **KeyVault** | Microsoft.Azure.Commands.KeyVault.Models.PSKeyVault | The Key Vault containing the credentials for AD account for joining the VM to the ActiveDirectory | |
| **Attempts** | int | The number of attempts | 10 |

## Description

This function gets the credentials for AD account for joining the VM to the ActiveDirectory from the specified KeyVault.
A retry mechanism is implemented if an error occurs until the number of attempts is reached.

## Examples

### Example 1

```powershell
Get-AdjoinCredential -KeyVault $CurrentHostPool.KeyVault
```
