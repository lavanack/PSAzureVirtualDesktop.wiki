# New-PsAvdRdcMan

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPool** | HostPool[] | The HostPool instances (From the `HostPool` PowerShell class). | |
| **Open** | Switch | Specify if we have to open (with [Remote Desktop Connection Manager](https://learn.microsoft.com/en-us/sysinternals/downloads/rdcman)) the generated file at the end of the function. | |
| **Install** | Switch | Specify if we have to download the [Remote Desktop Connection Manager](https://learn.microsoft.com/en-us/sysinternals/downloads/rdcman) executable and to copy it into the system32 folder | |
| **Update** | Switch | Specify if we have to update the existing file (if any) else we create a new one | |

## Description

This function create a .rdg file (used by [Remote Desktop Connection Manager](https://learn.microsoft.com/en-us/sysinternals/downloads/rdcman)) containing all  session hosts from the given `HostPool` PowerShell class instances.

- For the AD joined session hosts, the current logged on username is stored for the credentials (The password has to be manually set).
- For the Entra joined session hosts, the local admin credentials are stored (from the Keyvault property of the given `HostPool` PowerShell class instances)

## Examples

### Example 1

```powershell
New-PsAvdRdcMan -HostPool $HostPools -Install -Open
```
