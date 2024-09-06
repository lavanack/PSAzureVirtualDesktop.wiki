# Set-PsAvdMgBetaUsersGroupLicense

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **SkuPartNumber** | String | The SKU we will license (if available). | Microsoft_365_E5_(no_Teams) |
| **GroupDisplayName** | String | The Entra ID target group of the licenses. | |

## Description

This function assigns available licences (if available) from the given SKU to the given Entra ID group.

## Examples

### Example 1

```powershell
Set-PsAvdMgBetaUsersGroupLicense -GroupDisplayName 'AVD Users' -SkuPartNumber 'Microsoft_365_E5_(no_Teams)'
```
