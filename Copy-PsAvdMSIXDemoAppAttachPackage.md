# Copy-PsAvdMSIXDemoAppAttachPackage

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **Source** | String | The source enumeration (either 'GitHub' or 'WebSite') | |
| **Destination** | String | The destination where to copy the MSIX App Attach packages | |

## Description

This function copies the MSIX App Attach packages (*.vhd) from <https://github.com/lavanack/laurentvanacker.com/tree/master/Azure/Azure%20Virtual%20Desktop/MSIX/MSIX> to the given destination.

## Examples

### Example 1

```powershell
Copy-PsAvdMSIXDemoAppAttachPackage -Destination "\\msixhpnpadpocmpuse2XXX.file.core.windows.net\msix"
```
