# Welcome to the PSAzureVirtualDesktop wiki

<sup>*PSAzureVirtualDesktop v1.0.1*</sup>

Here you'll find all the information you need to use the PSAzureVirtualDesktop Powershell module, including details on available PowerShell classes and functions, current capabilities, and known issues, as well as information to help you deploy a proof of desktop Azure virtual. Concept thanks to PSAzureVirtualDesktop.

Please leave comments, feature requests, and bug reports in then
[issues section](/lavanack/PSAzureVirtualDesktop/issues) for this module.

## Table of Contents

- [Welcome to the PSAzureVirtualDesktop wiki](#welcome-to-the-psazurevirtualdesktop-wiki)
  - [Table of Contents](#table-of-contents)
  - [Getting started](#getting-started)
  - [Change Log](#change-log)
  - [What's Next](#whats-next)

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

## Change Log

A full list of changes in each version can be found in the [change log](https://github.com/lavanack/PSAzureVirtualDesktop/blob/main/CHANGELOG.md).

## What's Next

A list of potential changes or evolutions can be found in the [What's next log](https://github.com/lavanack/PSAzureVirtualDesktop/blob/main/Whatsnext.md).
