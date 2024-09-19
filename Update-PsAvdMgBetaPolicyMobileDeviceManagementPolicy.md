# Update-PsAvdMgBetaPolicyMobileDeviceManagementPolicy

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **GroupId** | String | The group ID to add  |  |
| **TimeoutInSeconds** | uint16 | The retry timeout expressed in seconds | 30 |

## Description

This function adds Adding the given group to windows Intune Enrollment selected groups

## Examples

### Example 1

```powershell
Update-PsAvdMgBetaPolicyMobileDeviceManagementPolicy -GroupId $AzADDeviceDynamicGroup.Id
```
