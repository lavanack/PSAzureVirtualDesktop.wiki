# Grant-PsAvdADJoinPermission

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **HostPoolId** | String | The Azure Virtual Desktop HostPool Id | |
| **NamePrefix** | String | The Name Prefix of the future new added session hosts | |
| **VMNumberOfInstances** | int | The number of sessions hosts to add to the given HostPool | |

## Description

This function gives the required AD permission to the given account to add computers in the ActiveDirectory. If the given user does not exist it is created.

## Examples

### Example 1

```powershell
Grant-PsAvdADJoinPermission -Credential $AdJoinCredential -OrganizationalUnit $OU.DistinguishedName
```
