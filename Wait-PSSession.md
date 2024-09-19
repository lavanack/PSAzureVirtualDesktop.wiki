# Wait-PSSession

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **ComputerName** | String[] | The computer names  |  |
| **Seconds** | int | The time expressed in seconds between two attempts | 30 |
| **Attempts** | int | The number of attempts | 10 |
| **PassThru** | Switch | returns the created  persistent Powershell sessions if specified |  |

## Description

This function creates a persistent Powershell sessions for given computers. If the number of created sessions is less than the number of computers, the function retries until all the sessions are created or all attempts are made.

The Powershell session are returned if -PassThru is specified.

## Examples

### Example 1

```powershell
Wait-PSSession -ComputerName $ComputerName -PassThru
```
