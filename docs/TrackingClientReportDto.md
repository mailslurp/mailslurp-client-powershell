# TrackingClientReportDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Campaign** | **String** |  | 
**Since** | **System.DateTime** |  | 
**Before** | **System.DateTime** |  | 
**SampledMessages** | **Int32** |  | 
**Truncated** | **Boolean** |  | 
**Images** | [**TrackingSignalCountsDto**](TrackingSignalCountsDto) |  | 
**Clicks** | [**TrackingSignalCountsDto**](TrackingSignalCountsDto) |  | 

## Examples

- Prepare the resource
```powershell
$TrackingClientReportDto = Initialize-maislurp-client-powershellTrackingClientReportDto  -Campaign null `
 -Since null `
 -Before null `
 -SampledMessages null `
 -Truncated null `
 -Images null `
 -Clicks null
```

- Convert the resource to JSON
```powershell
$TrackingClientReportDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

