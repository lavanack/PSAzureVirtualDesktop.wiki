# Get-PsAvdGroupPolicyDefinitionPresentationViaGraphAPI

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **GroupPolicyDefinition** | object[] | The HostPool instances (From the `HostPool` PowerShell class). | |

## Description

This function returns all group policy definition presentations for the given group policy definitions by using the Microsoft Graph API cmdlets
> [!NOTE]
> The [Get-PsAvdGroupPolicyDefinitionPresentationViaGraphAPI](Get-PsAvdGroupPolicyDefinitionPresentationViaGraphAPI) is doing the same job but using the Get-MgBeta* cmdlets

## Examples

### Example 1

```powershell
$RDSAVDGroupPolicyDefinitions = Get-MgGraphObject -Uri "https://graph.microsoft.com/beta/deviceManagement/groupPolicyDefinitions?`$filter=startsWith(categoryPath,'\Windows Components\Remote Desktop Services\Remote Desktop Session Host\Azure Virtual Desktop')"
$GroupPolicyDefinitionPresentation = Get-PsAvdGroupPolicyDefinitionPresentationViaGraphAPI -GroupPolicyDefinition $RDSAVDGroupPolicyDefinitions
```
