# Set-AdminConsent

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **applicationId** | String | The Application ID  |  |
| **context** | Object | The Azure Context | |

## Description

This function grants admin consent to an Azure EntraID app
This function was inspired from [https://stackoverflow.com/questions/63529599/how-to-grant-admin-consent-to-an-azure-aad-app-in-powershell](https://stackoverflow.com/questions/63529599/how-to-grant-admin-consent-to-an-azure-aad-app-in-powershell)

## Examples

### Example 1

```powershell
$ServicePrincipal = Get-MgBetaServicePrincipal -Filter "DisplayName eq '[Storage Account] XXX'"
$AzContext = Get-AzContext
Set-AdminConsent -context $AzContext -applicationId $ServicePrincipal.AppId
```
