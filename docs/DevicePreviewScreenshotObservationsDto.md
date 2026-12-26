# DevicePreviewScreenshotObservationsDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Surface** | **String** | Captured surface, for example INBOX_LIST. | [optional] 
**IdentityVerified** | **Boolean** | True when the captured row was matched to the test email before capture. | [optional] 
**IdentityMatchedBy** | **String** |  | [optional] 
**CapturedBeforeOpen** | **Boolean** |  | [optional] 
**OtherRowsMasked** | **Boolean** | True when other messages in the list were masked. | [optional] 
**TargetRow** | [**DevicePreviewRectDto**](DevicePreviewRectDto) |  | [optional] 
**RowText** | **String** | Text read from the email&#39;s row. | [optional] 
**TextSource** | **String** | How rowText was read, for example ACCESSIBILITY. | [optional] 
**SubjectVisibleCharacters** | **Int32** |  | [optional] 
**PreviewVisibleCharacters** | **Int32** |  | [optional] 

## Examples

- Prepare the resource
```powershell
$DevicePreviewScreenshotObservationsDto = Initialize-maislurp-client-powershellDevicePreviewScreenshotObservationsDto  -Surface null `
 -IdentityVerified null `
 -IdentityMatchedBy null `
 -CapturedBeforeOpen null `
 -OtherRowsMasked null `
 -TargetRow null `
 -RowText null `
 -TextSource null `
 -SubjectVisibleCharacters null `
 -PreviewVisibleCharacters null
```

- Convert the resource to JSON
```powershell
$DevicePreviewScreenshotObservationsDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

