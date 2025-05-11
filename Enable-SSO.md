# Enable-SSO

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **$HostPoolName** | String | The destination VM where to copy the logon script(s) | |

## Description

This function enables the Single Sign-On (SSO) feature for the given Azure Virtual Desktop hostpool name. The SSO feature allows users to log in to their session hosts without having to enter their credentials again.

## Examples

### Example 1

```powershell
Enable-SSO -HostPoolName $HostPoolName
```
