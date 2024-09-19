# Get-PsAvdGroupPolicyDefinitionPresentationViaCmdlet

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **GroupPolicyDefinition** | object[] | The HostPool instances (From the `HostPool` PowerShell class). | |

## Description

This function returns all group policy definition presentations for the given group policy definitions by using Get-MgBeta* cmdlets.

> [!NOTE]
> The [Get-PsAvdGroupPolicyDefinitionPresentationViaCmdlet](Get-PsAvdGroupPolicyDefinitionPresentationViaCmdlet) is doing the same job but using the Microsoft Graph API.

## Examples

### Example 1

```powershell
$RDSAVDGroupPolicyDefinitions = Get-MgBetaDeviceManagementGroupPolicyDefinition -Filter "startsWith(categoryPath,'\Windows Components\Remote Desktop Services\Remote Desktop Session Host\Azure Virtual Desktop')" -All
$GroupPolicyDefinitionPresentation = Get-PsAvdGroupPolicyDefinitionPresentationViaCmdlet -GroupPolicyDefinition $RDSAVDGroupPolicyDefinitions
```
