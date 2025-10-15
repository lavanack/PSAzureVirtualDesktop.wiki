# Remove-SSO

## Parameters

| Parameter    | DataType | Description                                                    | Default Value |
| ------------ | -------- | -------------------------------------------------------------- | ------------- |
| **HostPool** | object[] | The HostPool instances (From the `HostPool` PowerShell class). |               |

## Description

This function removes all SSO settings during the cleanup phase ([Remove-PsAvdHostPoolSetup](Remove-PsAvdHostPoolSetup.md)).

## Examples

### Example 1

```powershell
Remove-SSO -HostPool $HostPools
```
