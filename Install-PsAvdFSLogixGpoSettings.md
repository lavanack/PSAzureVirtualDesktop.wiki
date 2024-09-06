# Install-PsAvdFSLogixGpoSettingsings

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **Force** | Switch | Specify if we have to overwrite the existing ADML and or ADMX files (if any) | |

## Description

This function downloads (from <https://aka.ms/fslogix-latest>) and installs  the FSLogix GPO settings (ADML and ADMX files) into the local PolicyDefinitions folder of the Domain Controller (from which the function is executed).

## Examples

### Example 1

```powershell
Install-PsAvdFSLogixGpoSettingsings -Force
```
