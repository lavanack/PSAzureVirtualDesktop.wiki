# Get-AzVMVirtualNetwork

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **VM** | Microsoft.Azure.Commands.Compute.Models.PSVirtualMachine | The Azure VM for which you want to get the Virtual Network | $(Get-AzVMCompute \| Get-AzVM) |

## Description

This function returns the  Virtual Network Object for the given Azure VM.

## Examples

### Example 1

```powershell
Get-AzVMVirtualNetwork -VM $VM
```
