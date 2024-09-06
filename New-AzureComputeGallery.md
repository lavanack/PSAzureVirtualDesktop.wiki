# New-AzureComputeGallery

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **Location** | [string] | The Azure Compute Gallery primary location | EastUS |
| **targetRegions** | [string[]] | The target regions where the distributed Image Version is going to be replicated to | Location, "EastUS2" |
| **ReplicaCount** | int | The replica number | 1 |

## Description

This function creates a new Azure Compute Gallery with a hard-coded images based on the following image sources with some customizations:

- MicrosoftWindowsDesktop/Windows-11/win11-23h2-avd
- MicrosoftWindowsDesktop/Office-365/win11-23h2-avd-m365

## Examples

### Example 1

Create a new Azure Compute Gallery with default setting (EastUS and EastUS2 as target regions with 1 replica).

```powershell
New-AzureComputeGallery
```

### Example 2

This functions creates a new Azure Compute Gallery with default setting (FranceCentral and NorthEurope as target regions with 3 replicas).

```powershell
New-AzureComputeGallery -Location "FranceCentral" -targetRegions "NorthEurope" -ReplicaCount 3
```

> [!NOTE]
> I reused a previous work so more details are available on <https://github.com/lavanack/laurentvanacker.com/tree/master/Azure/Azure%20Virtual%20Desktop/Azure%20Image%20Builder#azureimagebuilderps1>
