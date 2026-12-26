# CreateTrackedEmailsResult
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BatchId** | **String** |  | 
**TrackingHost** | **String** |  | 
**Links** | [**TrackedLinkDto[]**](TrackedLinkDto) |  | 
**UntrackedLinks** | [**UntrackedLinkDto[]**](UntrackedLinkDto) |  | 
**HtmlTemplate** | **String** | Template output only: HTML containing {{mailslurp_tracking_token}} | [optional] 
**TextTemplate** | **String** |  | [optional] 
**Emails** | [**CreatedTrackedEmailDto[]**](CreatedTrackedEmailDto) |  | 
**Usage** | [**EmailTrackingUsageDto**](EmailTrackingUsageDto) |  | [optional] 

## Examples

- Prepare the resource
```powershell
$CreateTrackedEmailsResult = Initialize-maislurp-client-powershellCreateTrackedEmailsResult  -BatchId null `
 -TrackingHost null `
 -Links null `
 -UntrackedLinks null `
 -HtmlTemplate null `
 -TextTemplate null `
 -Emails null `
 -Usage null
```

- Convert the resource to JSON
```powershell
$CreateTrackedEmailsResult | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

