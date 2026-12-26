# DevicePreviewReviewDecisionDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** |  | 
**RunId** | **String** |  | 
**Decision** | **String** |  | 
**ActorSource** | **String** |  | 
**ActorDisplayName** | **String** |  | [optional] 
**ActorUserId** | **String** |  | [optional] 
**Comment** | **String** |  | [optional] 
**TargetId** | **String** |  | [optional] 
**TargetLabel** | **String** |  | [optional] 
**FeedbackId** | **String** |  | [optional] 
**CreatedAt** | **System.DateTime** |  | 

## Examples

- Prepare the resource
```powershell
$DevicePreviewReviewDecisionDto = Initialize-maislurp-client-powershellDevicePreviewReviewDecisionDto  -Id null `
 -RunId null `
 -Decision null `
 -ActorSource null `
 -ActorDisplayName null `
 -ActorUserId null `
 -Comment null `
 -TargetId null `
 -TargetLabel null `
 -FeedbackId null `
 -CreatedAt null
```

- Convert the resource to JSON
```powershell
$DevicePreviewReviewDecisionDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

