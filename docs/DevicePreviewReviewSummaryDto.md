# DevicePreviewReviewSummaryDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RunId** | **String** |  | 
**Status** | **String** |  | 
**Latest** | [**DevicePreviewReviewDecisionDto**](DevicePreviewReviewDecisionDto) |  | [optional] 
**History** | [**DevicePreviewReviewDecisionDto[]**](DevicePreviewReviewDecisionDto) |  | 
**ResolvedIds** | **String[]** | Requests marked resolved by the team | 
**DismissedIds** | **String[]** | Requests dismissed only by the current caller | 
**SlackUpdated** | **Boolean** | False if the review was saved but Slack needs a retry | [optional] 

## Examples

- Prepare the resource
```powershell
$DevicePreviewReviewSummaryDto = Initialize-maislurp-client-powershellDevicePreviewReviewSummaryDto  -RunId null `
 -Status null `
 -Latest null `
 -History null `
 -ResolvedIds null `
 -DismissedIds null `
 -SlackUpdated null
```

- Convert the resource to JSON
```powershell
$DevicePreviewReviewSummaryDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

