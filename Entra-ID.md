# Entra ID

This scenario is covered and the AVD and FSLogix settings are either via Registry Keys (take a look to the [Set-AVDRegistryItemProperty.ps1](Set-AVDRegistryItemProperty.ps1) and [Set-FSLogixRegistryItemProperty.ps1](Set-FSLogixRegistryItemProperty.ps1) files) or via Intune if you enable it (via the [EnableIntune()](https://github.com/lavanack/PSAzureVirtualDesktop/wiki/HostPool-PowerShell-Classes#hostpool-powershell-class--methods) function of the [HostPoo](https://github.com/lavanack/PSAzureVirtualDesktop/wiki/HostPool-PowerShell-Classes#hostpool-powershell-class-base-class)l Powershell Class.

The Intune settings are managed via the \*Intune\* functions.

> [!NOTE]
> MSIX is not supported with EntraID as explained here.
