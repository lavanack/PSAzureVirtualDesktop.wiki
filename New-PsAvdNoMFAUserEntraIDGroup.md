# New-PsAvdNoMFAUserEntraIDGroup

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **NoMFAEntraIDGroupName** | String | The name of the Entra ID group to use for excluding from MFA  | "No-MFA Users" |

## Description

This function creates (if needed) a new Entra ID group containing the users to exclude from MFA.

> [!NOTE]
> The "No-MFA Users" group (or whatever the `NoMFAEntraIDGroupName` is) will host the Service Principal used by the FSLogix file share as explained on <https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-hybrid-identities-enable?tabs=azure-portal%2Cintune#disable-multifactor-authentication-on-the-storage-account>

## Examples

### Example 1

```powershell
New-PsAvdNoMFAUserEntraIDGroup -NoMFAEntraIDGroupName "No-MFA Users"
```
