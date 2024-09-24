# Get-PsAvdGroupPolicyDefinitionPresentationViaCmdlet

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **GroupPolicyDefinition** | object[] | The Group Policy Definition | |

## Description

This function returns all group policy definition presentations for the given group policy definitions by using Get-MgBeta* cmdlets.

> [!NOTE]
> The [Get-PsAvdGroupPolicyDefinitionPresentationViaGraphAPI](Get-PsAvdGroupPolicyDefinitionPresentationViaGraphAPI) is doing the same job but using the Get-MgBeta* cmdlets

## Examples

### Example 1

```powershell
$RDSAVDGroupPolicyDefinitions = Get-MgBetaDeviceManagementGroupPolicyDefinition -Filter "startsWith(categoryPath,'\Windows Components\Remote Desktop Services\Remote Desktop Session Host\Azure Virtual Desktop')" -All
$GroupPolicyDefinitionPresentation = Get-PsAvdGroupPolicyDefinitionPresentationViaCmdlet -GroupPolicyDefinition $RDSAVDGroupPolicyDefinitions
```
