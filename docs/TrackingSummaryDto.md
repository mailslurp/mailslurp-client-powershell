# TrackingSummaryDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**GroupBy** | **String** | How tracked emails are grouped in a summary | 
**Rows** | [**TrackingSummaryRowDto[]**](TrackingSummaryRowDto) |  | 

## Examples

- Prepare the resource
```powershell
$TrackingSummaryDto = Initialize-maislurp-client-powershellTrackingSummaryDto  -GroupBy null `
 -Rows null
```

- Convert the resource to JSON
```powershell
$TrackingSummaryDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

