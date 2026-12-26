# DevicePreviewTargetCaptureDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Variant** | **String** | Capture variant, for example inbox_list. | 
**Status** | **String** |  | 
**FailureCode** | **String** |  | [optional] 
**ScreenshotId** | **String** | Screenshot for this capture once it is READY. | [optional] 

## Examples

- Prepare the resource
```powershell
$DevicePreviewTargetCaptureDto = Initialize-maislurp-client-powershellDevicePreviewTargetCaptureDto  -Variant null `
 -Status null `
 -FailureCode null `
 -ScreenshotId null
```

- Convert the resource to JSON
```powershell
$DevicePreviewTargetCaptureDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

