# New-PsAvdMFAForAllUsersConditionalAccessPolicy

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **ExcludeGroupName** | String[] | The name of the Entra ID group to use for excluding from MFA  | "No-MFA Users" |
| **DisplayName** | String[] | The Name of the Condition Access Policy | "[AVD] Require multifactor authentication for all users" |
| **IncludeUsers** | int | The user to include in the conditional Access Policy | @("All") |

## Description

This function creates or updates (if existing) a new conditional access policy to exclude some users from MFA.
> [!NOTE]
> The "No-MFA Users" group (or whatever the `ExcludeGroupName` is) will host the Service Principal used by the FSLogix file shares as explained on <https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-hybrid-identities-enable?tabs=azure-portal%2Cintune#disable-multifactor-authentication-on-the-storage-account>

## Examples

### Example 1

```powershell
New-PsAvdMFAForAllUsersConditionalAccessPolicy -HostPoolId $HostPoolId -NamePrefix $NamePrefix -VMNumberOfInstances $VMNumberOfInstances
```
