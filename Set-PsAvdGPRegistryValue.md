# Set-PsAvdGPRegistryValue

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **Name** | String | The GPO Name  |  |
| **Key** | String | The registry key to set | |
| **ValueName** | String | The registry value name to set | |
| **Type** | Microsoft.Win32.RegistryValueKind | The registry vaklue kind | |
| **Value** | Object | The registry value to set | |
| **TimeoutInSeconds** | uint16 | The retry timeout expressed in seconds | 30 |

## Description

This function sets a GPO registry value and was only created because sometimes Set-GPRegistryValue returns "Access Denied" so I implemented a retry policy with this function.

## Examples

### Example 1

```powershell
$null = Set-PsAvdGPRegistryValue -Name "MyFSLogixGPO"" -Key 'HKLM\SOFTWARE\FSLogix\Profiles' -ValueName "Enabled" -Type ([Microsoft.Win32.RegistryValueKind]::Dword) -Value 1 -Verbose
```
