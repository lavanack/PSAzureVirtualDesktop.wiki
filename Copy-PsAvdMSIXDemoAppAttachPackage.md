# Copy-PsAvdMSIXDemoAppAttachPackage

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **Destination** | String | The destination where to copy the MSIX AppAttach packages | |

## Description

This function copies the MSIX AppAttach packages (*.vhd) from <https://github.com/lavanack/laurentvanacker.com/tree/master/Azure/Azure%20Virtual%20Desktop/MSIX/MSIX> to the given destination.

## Examples

### Example 1

```powershell
Copy-PsAvdMSIXDemoAppAttachPackage -Destination "\\msixhpnpadpocmpuse2XXX.file.core.windows.net\msix"
```
