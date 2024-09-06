# Restart-PsAvdSessionHost

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **HostPool** | HostPool[] | The HostPool instances (From the `HostPool` PowerShell class). | |
| **Wait** | Switch | Specify if we have to wait all session host VMS restart before continuing | |

## Description

This function restarts all session hosts from the given `HostPool` PowerShell class instances.

## Examples

### Example 1

Restarts all session hosts from the given `HostPool` PowerShell class instances and waits all restarts completes.

```powershell

Restart-PsAvdSessionHost -HostPool $HostPools -Wait
```

### Example 2

Restarts all session hosts from the given `HostPool` PowerShell class instances and continues without waiting for restarts to complete.

```powershell

Restart-PsAvdSessionHost -HostPool $HostPools
```
