# TrackingSpendCapDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MaxTrackedEmails** | **Int64** |  | 
**Remaining** | **Int64** | Tracked emails left under the cap this period | 

## Examples

- Prepare the resource
```powershell
$TrackingSpendCapDto = Initialize-maislurp-client-powershellTrackingSpendCapDto  -MaxTrackedEmails null `
 -Remaining null
```

- Convert the resource to JSON
```powershell
$TrackingSpendCapDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

