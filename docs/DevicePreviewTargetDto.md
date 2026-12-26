# DevicePreviewTargetDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** |  | 
**RunId** | **String** |  | 
**CreditCost** | **Int64** |  | 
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
**Captures** | [**DevicePreviewTargetCaptureDto[]**](DevicePreviewTargetCaptureDto) | Extra captures for this target, such as the inbox list. Null when the run did not request any. The target status and primary screenshot always describe the opened email. | [optional] 

## Examples

- Prepare the resource
```powershell
$DevicePreviewTargetDto = Initialize-maislurp-client-powershellDevicePreviewTargetDto  -Id null `
 -RunId null `
 -CreditCost null `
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
$DevicePreviewTargetDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

