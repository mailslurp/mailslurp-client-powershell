# TrackingBatchDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** |  | 
**Campaign** | **String** |  | [optional] 
**Tags** | **String[]** |  | 
**Metadata** | **System.Collections.Hashtable** |  | 
**Subject** | **String** |  | [optional] 
**Output** | **String** | How tracked HTML is returned | 
**TrackOpens** | **Boolean** |  | 
**TrackClicks** | **Boolean** |  | 
**TrackingHost** | **String** |  | 
**RecipientCount** | **Int32** | Recipients when the batch was created, including any since deleted | 
**Links** | [**TrackedLinkDto[]**](TrackedLinkDto) |  | 
**HtmlTemplate** | **String** | Instrumented HTML containing {{mailslurp_tracking_token}}, when HTML was given | [optional] 
**TextTemplate** | **String** |  | [optional] 
**Engagement** | [**TrackingSummaryRowDto**](TrackingSummaryRowDto) |  | 
**CreatedAt** | **System.DateTime** |  | 

## Examples

- Prepare the resource
```powershell
$TrackingBatchDto = Initialize-maislurp-client-powershellTrackingBatchDto  -Id null `
 -Campaign null `
 -Tags null `
 -Metadata null `
 -Subject null `
 -Output null `
 -TrackOpens null `
 -TrackClicks null `
 -TrackingHost null `
 -RecipientCount null `
 -Links null `
 -HtmlTemplate null `
 -TextTemplate null `
 -Engagement null `
 -CreatedAt null
```

- Convert the resource to JSON
```powershell
$TrackingBatchDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

