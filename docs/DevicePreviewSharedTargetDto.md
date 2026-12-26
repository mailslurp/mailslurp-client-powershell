# DevicePreviewSharedTargetDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** |  | 
**RunId** | **String** |  | 
**Provider** | **String** |  | [optional] 
**ClientProfile** | **String** |  | [optional] 
**DeviceType** | **String** |  | [optional] 
**BrowserFamily** | **String** |  | [optional] 
**Platform** | **String** |  | [optional] 
**ColorScheme** | **String** |  | [optional] 
**Status** | **String** |  | [optional] 
**FailureCode** | **String** |  | [optional] 
**PrimaryScreenshotId** | **String** |  | [optional] 
**CreatedAt** | **System.DateTime** |  | 
**UpdatedAt** | **System.DateTime** |  | 
**Captures** | [**DevicePreviewTargetCaptureDto[]**](DevicePreviewTargetCaptureDto) | Extra captures this run asked for on this target, such as the inbox list. Null when the run asked for none. | [optional] 

## Examples

- Prepare the resource
```powershell
$DevicePreviewSharedTargetDto = Initialize-maislurp-client-powershellDevicePreviewSharedTargetDto  -Id null `
 -RunId null `
 -Provider null `
 -ClientProfile null `
 -DeviceType null `
 -BrowserFamily null `
 -Platform null `
 -ColorScheme null `
 -Status null `
 -FailureCode null `
 -PrimaryScreenshotId null `
 -CreatedAt null `
 -UpdatedAt null `
 -Captures null
```

- Convert the resource to JSON
```powershell
$DevicePreviewSharedTargetDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

