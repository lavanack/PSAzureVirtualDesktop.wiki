# Get-PsAvdLatestOperationalInsightsData

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **HostPool** | HostPool[] | The HostPool instances (From the `HostPool` PowerShell class). | |

## Description

This function gets the latest HeartBeat, Performance Counter and Event Log entry sent per Computer. The data is retrieved from the dedicated Azure Log Analytics workspaces (one per `HostPool` PowerShell class instance)is retrieved from the `Heartbeat`, `Perf` and `Event` tables. It is only used for manual checking after a deployment.

## Examples

### Example 1

```powershell
Get-PsAvdLatestOperationalInsightsData -HostPool $HostPools
```
