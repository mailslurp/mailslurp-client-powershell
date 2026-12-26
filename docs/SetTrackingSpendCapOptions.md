# SetTrackingSpendCapOptions
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MaxTrackedEmails** | **Int64** | Monthly maximum including the allowance; null removes the cap | [optional] 

## Examples

- Prepare the resource
```powershell
$SetTrackingSpendCapOptions = Initialize-maislurp-client-powershellSetTrackingSpendCapOptions  -MaxTrackedEmails null
```

- Convert the resource to JSON
```powershell
$SetTrackingSpendCapOptions | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

