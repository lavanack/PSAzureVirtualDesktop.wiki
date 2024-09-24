# New-PsAvdHostPoolCredentialKeyVault

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPool** | HostPool | The HostPool | |

## Description

This function creates a new key vault dedicated to given HostPool for storing the eventual secrets. The key vault is secured with a private endpoint.

## Examples

### Example 1

```powershell
New-PsAvdHostPoolCredentialKeyVault -HostPool $CurrentHostPool
```
