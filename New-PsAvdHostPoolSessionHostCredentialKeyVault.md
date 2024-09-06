# New-PsAvdHostPoolSessionHostCredentialKeyVault

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **Location** | String | The KeyVault Azure location | EastUS |
| **LocalAdminCredential** | PSCredential | The Local Administrator credentials | |
| **ADJoinCredential** | PSCredential | The credentials used for the AD join | |

## Description

This function creates a new key vault for storing the credentials that will be used by session hosts for the  local administrator and for the AD join in the given Azure location.

## Examples

### Example 1

Creates a new key vault for storing the credentials that will be used by session hosts for the  local administrator and for the AD join in the default Azure location (ie. "EastUs").

```powershell
New-PsAvdHostPoolSessionHostCredentialKeyVault -LocalAdminCredential $LocalAdminCredential -ADJoinCredential $ADJoinCredential
```

### Example 2

Creates a new key vault for storing the credentials that will be used by session hosts for the  local administrator and for the AD join in the FranceCentral Azure location.

```powershell
New-PsAvdHostPoolSessionHostCredentialKeyVault -Location "FranceCentral" -LocalAdminCredential $LocalAdminCredential -ADJoinCredential $ADJoinCredential
```
