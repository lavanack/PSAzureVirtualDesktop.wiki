# Update-PsAvdMgBetaUserUsageLocation

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **UsageLocation** | String | The 2-Letter ISO Region Name we want to set for the users as usage location | "US" |
| **Force** | Switch | If specified we update all users else only  users without an usage location| |

## Description

## Examples

### Example 1

Updating the usage location only for users without an usage location.

```powershell
Update-PsAvdMgBetaUserUsageLocation -UsageLocation "FR"
```

### Example 2

Updating the usage location only for <b>all</b> users.

```powershell
Update-PsAvdMgBetaUserUsageLocation -UsageLocation "FR" -Force
```
