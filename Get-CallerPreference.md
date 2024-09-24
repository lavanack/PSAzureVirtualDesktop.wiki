# Get-CallerPreference

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **Cmdlet** | Object | | The $PSCmdlet object from a script module Advanced Function. |
| **SessionState** | System.Management.Automation.SessionState | The $ExecutionContext.SessionState object from a script module Advanced Function. This is how the Get-CallerPreference function sets variables in its callers' scope, even if that caller is in a different| |
| **Name** | String[] | Optional array of parameter names to retrieve from the caller's scope. Default is to retrieve all preference variables as defined in the about_Preference_Variables help file (as of PowerShell 4.0). This parameter may also specify names of variables that are not in the about_Preference_Variables help file, and the function will retrieve and set those as well.| |

## Description

Script module functions do not automatically inherit their caller's variables, but they can be obtained through the $PSCmdlet variable in Advanced Functions. This function is a helper function for any script module Advanced Function; by passing in the values of $ExecutionContext.SessionState and $PSCmdlet, Get-CallerPreference will set the caller's preference variables locally.

>[!NOTE]
> More details on:
>
> - <https://github.com/sdoubleday/GetCallerPreference/blob/master/GetCallerPreference>.
> - <https://www.powershellgallery.com/packages/AsgGroup/2.0.6/Content/Private%5CGet-CallerPreference.ps1>

## Examples

### Example 1

Imports the default PowerShell preference variables from the caller into the local scope.

```powershell
 Get-CallerPreference -Cmdlet $PSCmdlet -SessionState $ExecutionContext.SessionState
```

### Example 2

Imports only the ErrorActionPreference and SomeOtherVariable variables into the local scope.

```powershell
Get-CallerPreference -Cmdlet $PSCmdlet -SessionState $ExecutionContext.SessionState -Name 'ErrorActionPreference', 'SomeOtherVariable'
```

### Example 3

Same as Example 2, but sends variable names to the Name parameter via pipeline input.

```powershell
'ErrorActionPreference','SomeOtherVariable' | Get-CallerPreference -Cmdlet $PSCmdlet -SessionState $ExecutionContext.SessionState
```
