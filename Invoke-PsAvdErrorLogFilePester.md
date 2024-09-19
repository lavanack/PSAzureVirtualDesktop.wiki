# Invoke-PsAvdErrorLogFilePester

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **LogDir** | String | The directory where to analyze the log files | |

## Description

This functions uses Pester to analyze the log files in the given directory and find some errors.

## Examples

### Example 1

```powershell
Invoke-PsAvdErrorLogFilePester -LogDir $CurrentLogDir
```
