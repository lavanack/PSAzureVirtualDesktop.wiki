# Update-PsAvdSystemAssignedAzVM

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **VM** | Microsoft.Azure.Commands.Compute.Models.PSVirtualMachine | The Azure VM for which you want to create a System Assigned Identity | $([Get-AzVMCompute](Get-AzVMCompute) \| [Get-AzVM](https://learn.microsoft.com/en-us/powershell/module/az.compute/get-azvm)) |

## Description

This function updates the VM by adding a System Assigned Identity.

>[!Note]
> This function is not used for the moment

## Examples

### Example 1

Updating the VM running this function by adding a System Assigned Identity.

```powershell
Update-PsAvdSystemAssignedAzVM 
```

### Example 2

Updating the specified VM running this function by adding a System Assigned Identity.

```powershell
Update-PsAvdSystemAssignedAzVM -VM $vm
```
