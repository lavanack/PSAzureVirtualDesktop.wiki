# New-PsAvdAzureMonitorBaselineAlertsDeployment

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **Location** | String | The Azure location to use for the ResourceGroup and the Log Analytics Workspace | |
| **HostPool** | HostPool[] | The HostPool instances (From the `HostPool` PowerShell class). | |
| **PassThru** | HostPool[] | Returns a process object for each process that the cmdlet started. By default, this cmdlet doesn't generate any output  | |

## Description

This function creates some [Azure Monitor Baseline Alerts](https://aka.ms/amba) for AVD based on [https://azure.github.io/azure-monitor-baseline-alerts/patterns/specialized/avd/](https://azure.github.io/azure-monitor-baseline-alerts/patterns/specialized/avd/)
The [https://raw.githubusercontent.com/Azure/azure-monitor-baseline-alerts/main/patterns/avd/avdArm.json](https://raw.githubusercontent.com/Azure/azure-monitor-baseline-alerts/main/patterns/avd/avdArm.json) JSON file is used as source template.

## Examples

### Example 1

```powershell
$AMBAResourceGroup = New-PsAvdAzureMonitorBaselineAlertsDeployment -Location $Location -HostPool $HostPool -PassThru
```
