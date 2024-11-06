# Expand-PsAvdMSIXImage

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPoolName** | String | The HostPool Name for which you want to deploy the MSIX App Attach package | |
| **ResourceGroupName** | String | The HostPool resource group name | |
| **Uri** | String | The URI on the Storage Account of the MSIX image VHD/VHDX file | |

## Description

This function adds the MSIX package(s) to the HostPool session hosts

## Examples

### Example 1

```powershell
$MSIXDemoPackages = Copy-PsAvdMSIXDemoAppAttachPackage -Destination "\\msixhpnpadpocmpuse2XXX.file.core.windows.net\msix"
foreach ($CurrentMSIXDemoPackage in $MSIXDemoPackages) {}
    Expand-AzWvdMsixImage -HostPoolName $CurrentHostPool.Name -ResourceGroupName $CurrentHostPoolResourceGroupName -Uri $CurrentMSIXDemoPackage
}
```
