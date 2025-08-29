# Welcome to the PSAzureVirtualDesktop wiki

<sup>*PSAzureVirtualDesktop v1.0.14*</sup>

Here you'll find all the information you need to use the PSAzureVirtualDesktop Powershell module, including details on available PowerShell classes and functions, current capabilities, and known issues, as well as information to help you deploy a proof of desktop Azure virtual. Concept thanks to PSAzureVirtualDesktop.

Please leave comments, feature requests, and bug reports in then
[issues section](/lavanack/PSAzureVirtualDesktop/issues) for this module.

## Table of Contents

- [Welcome to the PSAzureVirtualDesktop wiki](#welcome-to-the-psazurevirtualdesktop-wiki)
  - [Table of Contents](#table-of-contents)
  - [Getting started](#getting-started)
  - [Change Log](#change-log)
  - [What's Next](#whats-next)
  - [Notes](#notes)

## Getting started

To get started download [PSAzureVirtualDesktop](http://www.powershellgallery.com/packages/PSAzureVirtualDesktop/) from the [PowerShell Gallery](http://www.powershellgallery.com/packages/PSAzureVirtualDesktop/) and then unzip it to one of your PowerShell modules folders
(such as $env:ProgramFiles\WindowsPowerShell\Modules).

To install from the PowerShell gallery using PowerShellGet (in PowerShell 5.0)
run the following command:

```powershell
Find-Module -Name PSAzureVirtualDesktop -Repository PSGallery | Install-Module
```

To confirm installation, run the below command:

```powershell
Get-Module PSAzureVirtualDesktop -ListAvailable
```

You can find an example implementation [here](https://github.com/lavanack/laurentvanacker.com/tree/master/Azure/Azure%20Virtual%20Desktop/Setup)

## Change Log

A full list of changes in each version can be found in the [change log](https://github.com/lavanack/PSAzureVirtualDesktop/blob/main/CHANGELOG.md).

## What's Next

A list of potential changes or evolutions can be found in the [What's next log](https://github.com/lavanack/PSAzureVirtualDesktop/blob/main/Whatsnext.md).

## Notes

> [!NOTE]
> A check is done when loading the module to see if a newer version is available on [PowerShell Gallery](https://www.powershellgallery.com/). If a newer version is available, a message will be displayed in the console.
<!---
>
> This module uses some features available in the preview version of the [Az.DesktopVirtualization](<https://www.powershellgallery.com/packages/Az.DesktopVirtualization/>) module (v5.2.1+). If the 5.2.1-preview (or later) version is not installed, loading this module will automatically install it (or a higher version).
-->