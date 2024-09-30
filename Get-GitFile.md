# Get-GitFile

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **URI** | String | The Github repository URI. This can be a valid URI staring with <https://api.github.com/repos/><organisation\>/\<repository\>, <https://www.github.com/\><organisation\>/\<repository\> or <https://github.com/\><organisation\>/\<repository\> | |
| **FileRegExPattern** | String | The regular expression pattern to select the files we want ("\.vhdx?$" for instance to download all VHD and VHDX files)    | |
| **Destination** | String | The destination location | |

## Description

The function uses the Github API to get the list of files in the repository and then download the files that match the regular expression pattern in a given destination. The LFS files are managed.

> [!NOTE]
> More information [here](https://gist.github.com/fkraeutli/66fa741d9a8c2a6a238a01d17ed0edc5#retrieving-lfs-files)

## Examples

### Example 1

```powershell
$Destination = "\\msixhpnpadpocmpuse2XXX.file.core.windows.net\msix"
$URI = "https://api.github.com/repos/lavanack/laurentvanacker.com/contents/Azure/Azure%20Virtual%20Desktop/MSIX/MSIX"
$MSIXDemoPackage = Get-GitFile -URI $URI -FileRegExPattern "\.vhdx?$" -Destination $Destination -Verbose
```
