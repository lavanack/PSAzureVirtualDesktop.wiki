# New-PsAvdHostPoolBackup

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPool** | HostPool[] | The HostPool instances (From the `HostPool` PowerShell class). | |
| **Directory** | [string] | The location where to store the generated backup files | [Environment]::GetFolderPath("MyDocuments") |

## Description

This function *serializes* the given `HostPool` instances (by calling the  { `GetPropertyForJSON` method on each given `HostPool` instance) and stores the result in a JSON file in the given `Directory`. The backup file naming convention is HostPool_yyyyMMddHHmmss (where yyyyMMddHHmmss represents the current date and time).

## Examples

### Example 1

This functions backups the given `HostPool` PowerShell class instances into a JSON file in the default backup location (Documents folder of the currently logged on user on the Domain Controller).

```powershell
New-PsAvdHostPoolBackup -HostPool $HostPools
```

### Example 2

Backup the given `HostPool` PowerShell class instances into a JSON file in the C:\Backup folder.

```powershell
New-PsAvdHostPoolBackup -HostPool $HostPools -Directory "C:\Backup"
```
