# New-PsAvdScalingPlan

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPool** | HostPool[] | The HostPool instances (From the `HostPool` PowerShell class). | |

## Description

This function creates a Scalin Plan for the given `HostPool` PowerShell class instances (if the `ScalingPlan` property is set to `$true`).

## Examples

### Example 1

```powershell
New-PsAvdScalingPlan -HostPool $HostPools
```
