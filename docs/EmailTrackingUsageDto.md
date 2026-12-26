# EmailTrackingUsageDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PeriodStart** | **System.DateTime** |  | [optional] 
**PeriodEnd** | **System.DateTime** |  | [optional] 
**Included** | **Int64** |  | 
**Used** | **Int64** |  | 
**RemainingIncluded** | **Int64** |  | 
**OverageEnabled** | **Boolean** | Whether tracked emails beyond the allowance are billed rather than refused | 
**OverageThisPeriod** | **Int64** |  | 
**Warning** | **String** | A warning at 80% and 100% of the allowance, and at 90% of a spend cap | [optional] 
**SpendCap** | [**TrackingSpendCapDto**](TrackingSpendCapDto) |  | [optional] 

## Examples

- Prepare the resource
```powershell
$EmailTrackingUsageDto = Initialize-maislurp-client-powershellEmailTrackingUsageDto  -PeriodStart null `
 -PeriodEnd null `
 -Included null `
 -Used null `
 -RemainingIncluded null `
 -OverageEnabled null `
 -OverageThisPeriod null `
 -Warning null `
 -SpendCap null
```

- Convert the resource to JSON
```powershell
$EmailTrackingUsageDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

