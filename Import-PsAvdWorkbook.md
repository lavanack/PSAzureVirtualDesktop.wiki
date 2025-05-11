# Import-PsAvdWorkbook

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- | --- |
| **Location** | string | The dedicated resource group location | EastUS |


## Description

This function adds some useful Azure Virtual Desktop Workbooks :

- Deep Insights Workbook - AVD Accelerator: <https://raw.githubusercontent.com/Azure/avdaccelerator/main/workload/workbooks/deepInsightsWorkbook/deepInsights.workbook>
- Windows Virtual Desktop Workbook - Billy York: <https://raw.githubusercontent.com/scautomation/WVD-Workbook/master/galleryTemplate/template.json>"
- AVD Insights - Application-Insights-Workbooks: <https://raw.githubusercontent.com/microsoft/Application-Insights-Workbooks/master/Workbooks/Windows%20Virtual%20Desktop/AVD%20Insights/AVDWorkbookV2.workbook>"

## Examples

### Example 1

```powershell
Import-PsAvdWorkbook -Location $Location
```
